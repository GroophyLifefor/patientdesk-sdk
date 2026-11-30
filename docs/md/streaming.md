# Streaming

Three streaming paths are documented by PatientDesk. The SDK wraps all of them:

| Path | API | Use when |
| --- | --- | --- |
| HTTP TTS | `pd.speech.stream()` | One long text, play as it is generated. |
| WebSocket TTS | `pd.speech.socket()` | Many sentences over one connection (voice assistants). |
| WebSocket STT | `pd.audio.transcribeStream()` | Live microphone / phone audio, draft + final transcripts. |

## HTTP streaming (TTS)

```ts
for await (const pcm of pd.speech.stream({
  input: longText,
  response_format: "pcm", // any format, mp3 | opus | flac | aac included
})) {
  player.write(pcm);      // 48 kHz mono PCM16 (24 kHz for alania-v1)
}
```

- A streamed `wav` response starts with a 44-byte RIFF header whose length fields
  are `0xFFFFFFFF`, and the helper strips it.
- Network chunks can split a sample: the helper carries the leftover byte into
  the next frame.
- Long text is split at sentence boundaries server-side, with 250 ms of silence
  between parts.
- `mp3`, `opus`, `flac` and `aac` stream too, encoded as they are generated. The
  helper passes their bytes through unchanged, so feed them to a decoder.

`createRaw({ stream: true })` returns the raw `Response` if you want to handle
the body yourself.

## WebSocket (TTS)

`wss://voice.patientdesk.ai/v1/audio/speech/stream` keeps one connection open and
speaks sentences in order. Auth is `?key=` (or `{ token }` for a session token).

```ts
const socket = pd.speech.socket(
  {
    ready: (info) => console.log(info.model, info.sampleRate),
    speechStart: (info) => console.log(info.characters, "chars, disclosure", info.raw.disclosure),
    audio: (chunk) => player.write(chunk),   // binary PCM16 or G.711
    speechEnd: (info) => console.log(info.audioSeconds, "s,", info.inferMs, "ms"),
  },
  { model: "alania-v2", encoding: "mulaw", sampleRate: 8000 },
);

await socket.speak({ input: "Randevunuz oluşturuldu." }); // queued until `ready`
socket.stop();  // `speech_end` + `stopped` arrive, then the server closes
await socket.closed;
```

`speak()` accepts the same fields as `speech.create()` and messages are processed
one at a time. The connection can set `model`, `encoding` (`pcm_s16le`, `mulaw`,
`alaw`) and `sample_rate` for every message.

### Barge-in

`socket.cancel()` stops the oldest `speak` that has no `speech_end` yet, at once.
Its `speechEnd` arrives with `canceled: true` and the connection stays open. The
next queued `speak` starts in its turn. When the caller talks over the agent,
send one `cancel` per unfinished `speak` and drop buffered audio:

```ts
let unfinished = 0;
let muted = false;
const socket = pd.speech.socket({
  speechStart: () => (muted = false),
  audio: (chunk) => !muted && player.write(chunk),
  speechEnd: () => unfinished--,
});
const say = (input: string) => {
  unfinished++;
  return socket.speak({ input });
};

// The caller started talking:
muted = true;
player.clear();
for (let i = 0; i < unfinished; i++) socket.cancel();
```

- Audio already on its way before the cancel may still arrive. Drop it until the
  next `speechStart`.
- A `speak` is charged once its `speech_start` is sent, for all its input
  characters, even when a cancel cuts it short. One canceled before its
  `speech_start` gets only a `speech_end` (`audio_s: 0`, `canceled: true`) and is
  not charged.
- `speak()` and `cancel()` reach the server in call order. With no `speak`
  outstanding, `cancel()` does nothing.
- `close()` also stops the current `speak`, but the next reply then needs a new
  connection.

### LLM token streaming

Instead of whole sentences, send tokens as your LLM produces them. The server
buffers `text_delta` text and speaks it at sentence boundaries. `textFlush()`
speaks what is left when the turn ends.

```ts
for await (const token of llm.stream(prompt)) {
  socket.textDelta(token, { voice: "alania2-f1" });
}
socket.textFlush();
```

`textDelta()`, `textFlush()`, `speak()` and `cancel()` share one queue, so they
reach the server in call order.

## WebSocket (STT)

`wss://voice.patientdesk.ai/v1/audio/stream` takes raw PCM and emits a `final`
transcript shortly after each sentence ends. Auth is `?key=` (or `{ token }`).

```ts
const stream = pd.audio.transcribeStream(
  {
    ready: (info) => console.log("quota", info.quota),
    vad: (info) => (meter.level = info.active ? 1 : 0),
    partial: (draft) => console.log("…", draft),
    final: (text, raw) => console.log(text, raw.start, raw.end, raw.audio_s, raw.rtf),
    stopped: (info) => console.log("billed", info.audioSeconds),
    error: (message) => console.error(message),
  },
  { sampleRate: 16000, eagerFinal: true, partials: true, partialMs: 200, minSilenceMs: 450 },
);

stream.sendAudio(pcmChunk); // raw 16-bit PCM, mono
stream.stop();              // finalizes the open sentence, then the server closes
await stream.closed;
```

| Option | Default | Notes |
| --- | --- | --- |
| `sampleRate` | `16000` | Input rate; the server resamples (8 kHz telephony works). |
| `eagerFinal` | `true` | Finalize without waiting for the silence threshold (~120 ms sooner). |
| `partials` | off | Ask for draft `partial` events while a sentence is spoken. |
| `partialMs` | server | Draft interval in milliseconds. |
| `minSilenceMs` | server | Silence in milliseconds before a final, 200–2000. |
| `token` | unset | Use `?token=` instead of the API key. |
| `extra` | unset | Merged into the `start` frame. |

Events: `ready` (`model`, `quota.remaining_s`), `vad` (`prob`, `active`),
`segment_start`, `partial`, `segment_end`, `final` (`text`, `start`, `end`,
`audio_s`, `infer_ms`, `rtf`), `stopped` (`audio_s`), `error`, `close`.

`minSilenceMs` sets the pause the server waits for before it closes a sentence.
A shorter silence answers sooner but treats pauses inside a sentence as the end:
on Turkish speech, 250 ms split a sentence in the middle. For phone calls, start
at 400–500 ms and measure on your own calls. A value outside 200–2000 returns
`bad_request`. `eagerFinal` starts its decode at a 400 ms pause, so it gains
nothing with a `minSilenceMs` of 400 or less.

With 40–100 ms of audio per binary frame the server has enough to work with.
`examples/stt-live.mjs` does exactly that.

## Requirements

Streaming needs a `WebSocket` implementation. In Node 20 and 21 there is no
global `WebSocket`, so inject one. From Node 22 the global exists.

```ts
import WebSocket from "ws";
import { PatientDesk } from "patientdesk-sdk";

const pd = new PatientDesk({ apiKey, WebSocket });
```

If no implementation is available, `transcribeStream()` / `socket()` throws a
`PatientDeskError` with code `no_websocket` before opening anything.

## Known flakiness

The Websocket handshake is intermittently refused: a fresh socket sometimes
closes with code `1006` before the `ready` frame. Retry two or three times before
treating it as a client bug, the live suites do exactly that.

Authentication is passed in the URL for a browser `WebSocket`, which cannot set
headers. Treat the URL as a secret and do not log it.
