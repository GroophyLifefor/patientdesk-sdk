# Streaming & dialogue
Start playing while audio is generated: HTTP stream: true (WAV, PCM, G.711 and compressed MP3/Opus/FLAC/AAC), WebSocket (speak or text_delta), or multi-speaker /v1/audio/dialogue.
## HTTP streaming
With stream: true the body starts with a 44-byte WAV header by default, followed by raw PCM16 as it is generated: little-endian, mono, 48 kHz on Alania-2.5 and Alania-2, and 24 kHz on Alania-1. Because stream length is unknown upfront, the WAV header's size fields are 0xFFFFFFFF.
- Streaming supports every format: wav, pcm, mulaw, alaw, plus compressed mp3, opus (Ogg), flac and aac. pcm is headerless samples with the rate in Content-Type: audio/L16; rate=48000. For phone lines see Telephony (8 kHz).
- Network chunks may split a PCM16 sample: carry a leftover byte over to the next chunk.
- Long text is split at sentence boundaries with natural pauses between parts.
- x-audio-seconds is not sent on a stream: it is not known until the audio ends.
curl -N https://voice.patientdesk.ai/v1/audio/speech \
-H "Authorization: Bearer pd_live_..." \
-H "Content-Type: application/json" \
-d '{ "model": "alania-v2.5", "voice": "alania2-f1", "input": "Randevunuz oluşturuldu.", "stream": true }' \
| ffplay -autoexit -nodisp - # 48 kHz PCM16 as it is generated
## 48 kHz playback in the browser
The Browser tab of the HTTP streaming example schedules each chunk with Web Audio. What matters:
- Create buffers at the right rate: createBuffer(1, n, 48000). Read the rate from byte 24 of the WAV header, or from speech_start.sample_rate on a WebSocket; Alania-1 is 24 kHz.
- new AudioContext({ sampleRate: 48000 }) avoids needless resampling; if the device runs at another rate, the browser converts.
- Schedule each chunk at the end of the previous one; a 50 ms margin on the first avoids a stutter.
- An AudioContext only plays after a user gesture; start the request from a click.
## Latency
On Alania-2.5, a streamed request gets its first audio in about 180 ms through the public API including network (~51 ms server-side TTFA). What you measure depends on your network and distance to the servers. The x-queue-wait-ms header reports the time the request waited for a generation slot.
## WebSocket
WSSwss://voice.patientdesk.ai/v1/audio/speech/stream
For an application that speaks many sentences in a row, such as a voice agent, use one connection. Each speak message returns one audio stream and the connection stays open; when streaming tokens from an LLM, you can also send text_delta + text_flush. Authenticate with ?key= or ?token=; ?model=alania-v2 or ?model=alania-v1 overrides the connection's default model. For a phone line, ?encoding=mulaw (or alaw) sends 8 kHz G.711.
WebSocket
const ws = new WebSocket("wss://voice.patientdesk.ai/v1/audio/speech/stream?key=pd_live_...");
ws.binaryType = "arraybuffer";
let rate = 48000;
ws.onmessage = (e) => {
if (e.data instanceof ArrayBuffer) return play(new Int16Array(e.data), rate); // PCM16 mono
const m = JSON.parse(e.data);
if (m.type === "ready") ws.send(JSON.stringify({
type: "speak",
model: "alania-v2.5",
voice: "alania2-f1",
input: "Randevunuz yarın saat 14:05 için oluşturuldu.",
}));
if (m.type === "speech_start") rate = m.sample_rate; // 48000 (24000 for alania-v1)
if (m.type === "speech_end") ws.send(JSON.stringify({ type: "stop" }));
if (m.type === "error") console.error(m.code, m.message);
};
### Messages you send
speakJSON
input is required. Every field of the HTTP body works: model, voice, style, instructions, speed, style_strength, voice_description, reference_audio (base64), reference_text, consent, pronunciations, cfg, temperature, seed, sample_rate; encoding (pcm_s16le, mulaw, alaw) overrides the connection's output for this message. Messages run in order; only cancel takes effect at once.
text_delta · text_flushJSON
For LLM token streaming: send text chunks with {"type":"text_delta","text":"…","voice":…} and the server buffers and speaks at sentence boundaries. Send {"type":"text_flush"} when the turn ends to speak the remaining text immediately.
cancelJSON
Stops the speak in progress at once: its audio ends, its speech_end arrives with "canceled": true, and the connection stays open; the next queued speak starts in its turn. Each cancel ends the oldest speak not yet ended, so one cancel per outstanding speak silences them all. With none outstanding it does nothing. See Barge-in.
stopJSON
Answered with stopped, then the connection closes. close does the same.
### Messages you receive
readyJSON
model, voice, sample_rate, encoding, models, usage. The connection is ready; usage is your remaining allowance.
speech_startJSON
characters, model, voice, sample_rate, encoding (pcm_s16le, mulaw or alaw), disclosure. Arrives before the audio of each speak.
binaryPCM16 · G.711
Audio, mono: PCM16, or one byte a sample when encoding is mulaw/alaw. On Alania-2.5 and Alania-2 messages are usually 0.16 seconds (7,680 samples at 48 kHz); the last one may be shorter.
speech_endJSON
audio_s, infer_ms; canceled: true when a cancel stopped it. This speak is done.
stoppedJSON
The reply to stop.
errorJSON
message, code, category, retry_after. After an unknown message type the connection stays open; after any other error it closes.
Example message stream
{"type":"ready","model":"alania-v2.5","voice":"alania2-f1","sample_rate":48000,"encoding":"pcm_s16le","models":["alania-v1","alania-v2","alania-v2.5","antalia-mini"],"usage":{"unit":"characters","used":1204,"quota":100000,"remaining":98796,"free":true,"free_until":null}}
{"type":"speech_start","characters":45,"model":"alania-v2.5","voice":"alania2-f1","sample_rate":48000,"encoding":"pcm_s16le","disclosure":"ai-generated"}
<binary PCM16 frames, 0.16 s each>
{"type":"speech_end","audio_s":3.2,"infer_ms":…}
{"type":"stopped"}
Error message
{"type":"error","message":"Cloning a voice needs `consent: true`: …","code":"consent_required","category":"invalid_request_error","retry_after":0}
### Barge-in
- When the caller talks over the agent, send one {"type":"cancel"} for each speak you sent that has no speech_end yet, and stop playing what you have buffered. Audio already on its way before the cancel may still arrive; drop binary messages until the next speech_start.
- A speak is charged once its speech_start is sent: all of its input characters, even when a cancel or a closed connection cuts it short. A speak canceled before its speech_start (one still queued, say) gets only a speech_end (audio_s: 0, canceled: true) and is not charged.
- Closing the connection also stops the speak in progress, but the next reply then needs a new connection. cancel keeps it open.
## Compressed formats
Choose mp3, opus (Ogg), flac or aac in response_format to save bandwidth on mobile apps and web players. Every compressed format works in both full and streaming (stream: true) HTTP requests via incremental encoding.
## Multi-speaker dialogue
POSThttps://voice.patientdesk.ai/v1/audio/dialogue
Synthesize a multi-speaker conversation (podcast, training script, call-center demo) in one HTTP request with natural speaker-change pauses. Up to 64 turns and 10,000 total characters are supported; each turn can set its own voice, style/instructions, speed and pause_after_ms (default pause_ms: 380). Pass timestamps: true to receive per-turn timings in x-timestamps.
curl https://voice.patientdesk.ai/v1/audio/dialogue \
-H "Authorization: Bearer pd_live_..." \
-H "Content-Type: application/json" \
--output diyalog.wav \
--data-binary @- <<'JSON'
{
"model": "alania-v2.5",
"pause_ms": 250,
"turns": [
{ "voice": "alania2-f1", "style": "reception-smile", "text": "Merhaba, PatientDesk destek hattına hoş geldiniz!" },
{ "voice": "alania2-oncel", "text": "Merhaba, yarınki randevumu saat on beşe alabilir miyiz?" },
{ "voice": "alania2-f1", "style": "support-warm", "text": "Tabii ki, hemen güncelliyorum." }
]
}
JSON
## Telephony (8 kHz)
A phone line carries 8 kHz G.711. response_format: "mulaw" (μ-law, North America and Japan) or "alaw" (A-law, Türkiye and Europe) returns audio in that form directly, headerless, one byte a sample; there is nothing to resample. It works on streams and on the WebSocket too.
- sample_rate picks another rate: 8000, 16000, 22050, 24000, 44100 or 48000 (up to the model's own). G.711 defaults to 8000, everything else to the model's rate. For example "response_format": "pcm", "sample_rate": 16000 gives 16 kHz PCM16.
- The conversion runs on the server as the audio is made and adds no time to the first audio. 8 kHz μ-law is 12 times less data than 48 kHz PCM16.
- Content-Type states the format and rate: audio/PCMU; rate=8000, audio/PCMA; rate=8000, audio/L16; rate=16000.
