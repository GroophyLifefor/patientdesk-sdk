# Migrating to Alania-2.5
Alania-2.5 is now the default model. Requests that name no model reach Alania-2.5. To stay on Alania-2 send model: "alania-v2"; to stay on Alania-1 send model: "alania-v1".
## What changed
| alania-v1 | alania-v2 | alania-v2.5 |
Default | No (legacy) | No | Yes |
Sample rate | 24 kHz | 48 kHz | 48 kHz |
Voices | alania | 11 built-in voices | 11 built-in voices (all natively trained) |
Turkish style & design | No | Translated to English | Native (zero translation, 0% leak) |
Speed & style strength | No | No | speed (0.7–1.4) · style_strength (0–3) |
TR+EN code-switching | No | Basic | Native bilingual |
Inline tags | No | No | [sigh], [laugh], [pause], [gasp] |
Compressed streaming | Supported | Supported | mp3, opus, flac, aac |
temperature | 0–2.0, def. 0.30 | 0.6–2.0, def. 1.0 | 0.6–2.0, def. 1.0 |
Price | $0.015 · ₺0,75 / 1k chars | The same | The same |
## Where your request goes
You send | Now |
No model, no voice | Alania-2.5, alania2-f1, 48 kHz |
No model, voice: "alania" | Alania-2.5, alania2-f1, 48 kHz |
model: "alania-v2" | Alania-2, unchanged (including LoRA professional clones) |
No model, voice: "alania-v1" | Alania-1, unchanged |
model: "alania-v1" | Alania-1, unchanged |
model: "tts-1" (OpenAI names) | Alania-2.5 |
## Staying on Alania-2 or Alania-1
To pin requests to Alania-2, send model: "alania-v2" (or ?model=alania-v2 on WebSocket); to stay on Alania-1, send model: "alania-v1" (?model=alania-v1).
curl https://voice.patientdesk.ai/v1/audio/speech \
-H "Authorization: Bearer pd_live_..." \
-H "Content-Type: application/json" \
-d '{ "model": "alania-v1", "input": "Merhaba, randevunuz onaylandı.", "voice": "alania" }' \
--output merhaba-v1.wav # audio/wav, 24 kHz mono
## Getting the most out of Alania-2.5
- Send model: "alania-v2.5" (or omit model). All alania2-* voice ids and 48 kHz output stay identical.
- Write style instructions and voice descriptions directly in Turkish with zero translation overhead.
- Use speed (0.7–1.4) for pacing, style_strength (0–3) for Dual-CFG control, all 12 ready styles (+formal, confident, firm), and [sigh]/[laugh]/[pause] inline tags.
- Try POST /v1/audio/dialogue for multi-speaker scenes and WebSocket text_delta / text_flush for incremental LLM streaming.
