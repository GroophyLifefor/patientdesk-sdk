# Text to speech

Alania is PatientDesk's text-to-speech model. One endpoint, `POST /audio/speech`,
takes JSON and returns the audio itself as the response body.

> **Default model:** since 0.3.0 the SDK sends `alania-v2.5` + `alania2-f1`
> (48 kHz) when you pass no model, the same as the API. Pass
> `model: "alania-v2"` or `model: "alania-v1"` to stay on an earlier release. See
> [Upgrading to 0.3.0](0.3.0.md).

## Basic call

```ts
const speech = await pd.speech.create({
  model: "alania-v2.5",
  voice: "alania2-f1",
  input: "Yarın saat 14:05 için randevunuz var.",
  response_format: "mp3",
});

speech.contentType;   // "audio/mpeg"
speech.disclosure;    // "ai-generated" (x-disclosure)
speech.model;         // "alania-v2" (x-model)
speech.characters;    // billed characters (x-characters; 0 for antalia-mini)
speech.audioSeconds;  // x-audio-seconds (absent while streaming)
speech.queueWaitMs;   // x-queue-wait-ms
```

`create()` returns a `SpeechResponse`, a thin view over the one response body.

| Member | Type | Notes |
| --- | --- | --- |
| `response` | `Response` | The raw response. Its body can be read once. |
| `contentType` | `string` | From the `Content-Type` header, or the format table. |
| `disclosure` | `string \| null` | `x-disclosure`, normally `ai-generated`. |
| `requestId` | `string \| null` | `x-request-id`; share it in support requests. |
| `model` | `string \| null` | `x-model`. |
| `characters` | `number \| null` | Billed characters. |
| `audioSeconds` | `number \| null` | Duration of the generated audio. |
| `queueWaitMs` | `number \| null` | Time spent waiting for a generation slot. |
| `sampleRate` | `number \| null` | Parsed from `Content-Type` (`rate=`), when present. |
| `arrayBuffer()` | `Promise<ArrayBuffer>` | Whole audio. |
| `blob()` | `Promise<Blob>` | Whole audio with the right `type`. |
| `stream()` | `ReadableStream<Uint8Array> \| null` | The raw body stream. |

Read the body **once**. Pick one of `arrayBuffer`, `blob` or `stream`.

## Common parameters

| Field | Type | SDK default | Notes |
| --- | --- | --- | --- |
| `input` | `string` | required | Turkish or bilingual Turkish + English, up to 5,000 characters. Longer text throws `RangeError`. alania-v2.5 reads the tags `[sigh]`, `[laugh]`, `[pause]`, `[gasp]`. |
| `model` | `string` | `"alania-v2.5"` | `alania-v2.5`, `alania-v2`, `alania-v1`, `antalia-mini` (free). |
| `voice` | `string` | model's voice | Defaults: `alania2-f1` (v2.5 and v2), `alania` (v1), `antalia-mini`. One of the built-ins (see Built-in voices), a voice name, or a saved voice id. |
| `response_format` | `TtsFormat` | `"wav"` | `wav`, `mp3`, `opus`, `flac`, `aac`, `pcm`, `mulaw`, `alaw`. |
| `sample_rate` | `number` | model's rate | `8000`, `16000`, `22050`, `24000`, `44100`, `48000` (capped at the model). G.711 defaults to 8000. |
| `temperature` | `number` | server side | v1: 0–2.0 (default 0.30) · v2.5 and v2: 0.6–2.0 (default 1.0). |
| `seed` | `number` | unset | Same text + seed + settings reproduce the same audio. |
| `stream` | `boolean` | `false` | Stream the audio as it is generated; see [Streaming](streaming.md). |
| `timestamps` | `boolean` | unset | Chunk and word timings in `x-timestamps`, read as `speech.timestamps`. Non-streaming requests only. |
| `extra` | `Record<string, unknown>` | unset | Merged into the body for forward compatibility. |

## Built-in voices

| Voice | Note |
| --- | --- |
| `alania2-f1` | Female, the default voice on Alania-2.5 and Alania-2. |
| `alania2-nisa` | Female, gentle and playful. |
| `alania2-oncel` | Male, mature and reassuring. The default male voice. |
| `alania2-m1` | Male. |
| `alania2-emre` | Male, smooth and thoughtful. |
| `alania2-fikri` | Male, clear and gentle. |
| `alania2-sezgin` | Male, soft-spoken and breathy. |
| `alania2-selin` | Female, relaxed and friendly. |
| `alania2-lina` | Female, warm and calm. |
| `alania2-melisa` | Female, bright and energetic. |
| `alania2-nil` | Female, warm and enthusiastic. |
| `alania` | Alania-1 male, only with `model: "alania-v1"` (the request alias for `alania-v1`). |
| `antalia-mini` | Antalia-2 Mini male, the free model. Use it with `model: "antalia-mini"`, or with this voice and no model. |

The named voices also accept their bare name (`"nisa"`, `"öncel"` or `"oncel"`
for Öncel, or `"male"` / `"erkek"`). `alania2-m2` and `alania2-f2` were retired
on 12 October 2026, so requests naming them get `400 unknown_voice`. The nine
named voices are designed voices (no actor recordings). On Alania-2.5 all 11
built-in voices are trained into the model. On Alania-2 the named ones speak from
a fixed reference and drift a little further from their timbre with a style or
`instructions`.

## Alania-2.5 and Alania-2 fields

| Field | Type | Notes |
| --- | --- | --- |
| `style` | `string` | One of 12 ready styles: `support-warm`, `support-calm`, `sales-energetic`, `reception-smile`, `apologetic`, `empathetic`, `slow`, `fast`, `whisper`, `formal`, `confident`, `firm` (`pd.styles.list()`). Cannot combine with `instructions`/`voice_description`. |
| `instructions` | `string` | How to speak, ≤200 characters, no parentheses. alania-v2.5 reads Turkish and English natively. alania-v2 translates non-English. |
| `speed` | `number` | alania-v2.5 only: 0.7–1.4, default 1.0 (0.85 slower, 1.2 faster). |
| `style_strength` | `number` | alania-v2.5 only: 0–3, default 1.0. Strengthens or softens `instructions`/`style`. |
| `voice_description` | `string` | Design a new voice from a Turkish or English description, ≤200 characters. Combine with `seed` to reproduce it. |
| `reference_audio` | `Uint8Array \| ArrayBuffer \| Blob \| string` | Clone from a 3–30 s sample (≤10 MB); bytes or base64/data URI. |
| `reference_text` | `string` | Transcript of the sample (≤1,000 chars). Accepted, not used. |
| `consent` | `boolean` | Required with `reference_audio`: declares the speaker consented. |
| `pronunciations` | `object \| array` | Per-request overrides, e.g. `{ PatientDesk: "Peyşınt Desk" }` (≤200). Beats the saved dictionary. |
| `cfg` | `number` | 1.0–5.0 guidance strength (default 2.0, design 2.5 on v2.5 and 3.0 on v2). |
| `top_p` | `number` | alania-v1 only (0.01–1.0, default 0.9). alania-v2.5 and alania-v2 ignore it. |

A field the chosen model does not support is rejected with `unsupported_field`,
not silently ignored: `style` or cloning on `alania-v1`, `speed` on `alania-v2`.
Professional (LoRA-tuned) voices run on `model: "alania-v2"`. Likewise `instructions` +
`voice_description` (or `style`) is rejected with `conflicting_fields`.

## Output formats

| `response_format` | `contentType` | Notes |
| --- | --- | --- |
| `wav` | `audio/wav` | 16-bit mono; 48 kHz (v2.5 and v2) or 24 kHz (v1). |
| `pcm` | `audio/L16` | Headerless; the rate is in `Content-Type` (`audio/L16; rate=48000`). |
| `mulaw` | `audio/PCMU` | Headerless G.711, one byte per sample, 8 kHz by default. |
| `alaw` | `audio/PCMA` | Same, A-law. |
| `mp3` | `audio/mpeg` | |
| `opus` | `audio/ogg` | |
| `flac` | `audio/flac` | |
| `aac` | `audio/aac` | |

When the server sends a `Content-Type`, it wins over the table.

## Streaming

```ts
// Yields PCM as it is generated. Strips the streamed WAV header and carries a
// sample split across network chunks.
for await (const pcm of pd.speech.stream({ input: longText })) {
  player.write(pcm); // 48 kHz mono PCM16 (24 kHz for alania-v1)
}
```

`createRaw()` skips the wrapper: pass `stream: true` and read `response.body`
yourself. Every format streams, `mp3`, `opus`, `flac` and `aac` included.
`stream()` passes compressed bytes through as they arrive. For many sentences
over one connection, use the WebSocket session, see [Streaming](streaming.md).

## Dialogue

`pd.speech.dialogue()` speaks a multi-speaker conversation in one request
(`POST /audio/dialogue`), with natural pauses between speakers. It takes up to
64 turns and 10,000 characters of text, and returns the same `SpeechResponse`
as `create()`.

```ts
const audio = await pd.speech.dialogue({
  pause_ms: 250, // between speakers; the API default is 380
  timestamps: true,
  turns: [
    { voice: "alania2-f1", style: "reception-smile", text: "Merhaba, hoş geldiniz!" },
    { voice: "alania2-oncel", text: "Randevumu yarın saat on beşe alabilir miyiz?" },
    { voice: "alania2-f1", style: "support-warm", text: "Tabii, hemen güncelliyorum.", pause_after_ms: 600 },
  ],
});
audio.timestamps; // per-turn timings from x-timestamps
```

Each turn can set `voice`, `style` or `instructions`, `speed` and
`pause_after_ms`. Billing counts the total text, at the same per-character
price. Empty turns, more than 64 turns, or more than 10,000 characters throw
before any request is sent.

## Splitting long text

Alania accepts at most 5,000 characters. Split on sentence boundaries and join
the resulting files with `ffmpeg` if you need a single recording.

```ts
const chunks = splitBySentence(longText, 5000);
for (const [i, chunk] of chunks.entries()) {
  const speech = await pd.speech.create({ input: chunk, response_format: "mp3" });
  await Deno.writeFile(`part-${i}.mp3`, new Uint8Array(await speech.arrayBuffer()));
}
```

## Saving voices

A clone or a design can be saved once and then used by id:

```ts
await pd.voices.save({ name: "Sesim", file: sampleBytes, consent: true });
await pd.voices.save({ name: "Danışman", voice_description, seed: 4242, input: designText });
await pd.speech.create({ model: "alania-v2", voice: savedId, input: "Merhaba" });
```

## Errors

Invalid local input throws before any request: `TypeError` for an empty `input`,
`RangeError` for text over 5,000 characters or a `reference_audio` over 10 MB.
Request failures throw `PatientDeskError`. See [Errors](errors.md).
