# Style instructions
Tell a voice how to speak directly in Turkish or English with instructions, pick from 12 ready styles, or dial pacing with speed and inline expression tags.
In the Python and Node OpenAI SDKs, instructions is a regular argument; nothing extra is needed.
curl https://voice.patientdesk.ai/v1/audio/speech \
-H "Authorization: Bearer pd_live_..." \
-H "Content-Type: application/json" \
-d '{ "model": "alania-v2.5",
"input": "Randevunuz yarın saat 14:05 için oluşturuldu.",
"voice": "alania2-f1",
"instructions": "Sıcak ve sakin bir tonla konuşan kadın.",
"speed": 1.0 }' \
--output randevu.wav
With an instruction
-
-
## Writing instructions
- Write directly in Turkish or English: Alania-2.5 processes the instruction natively on our own servers with no external translation service and no stream start delay.
- Describe the delivery concretely: pace, loudness, pitch, emotion and tone (“Sıcak ve samimi bir tonla konuşan kadın.”, “Fısıldayarak, çok alçak sesle.”, “Whisper softly.”).
- At most 200 characters. No parentheses.
- To amplify or soften the effect of an instruction or style on Alania-2.5, send style_strength (0.0–3.0, default 1.0).
- If you target the previous alania-v2 model, non-English or long instructions are translated to a short English tag first, and instructions over 40 characters may add ~0.4 s to first streamed audio.
Example instruction | When |
Fısıldayarak, alçak sesle. | Quiet settings, night-time notices |
Sıcak, sakin ve güven veren bir tonla. | Patient calls, support and test results |
Yavaş, tane tane ve net konuşan kadın. | Appointment reminders, addresses and numbers |
Neşeli ve enerjik bir tonda. | Greetings and campaigns |
Resmî ve ciddi bir haber spikeri gibi. | Official announcements |
Whisper softly. | English instructions work natively too |
## Speed control, style strength and inline tags
On Alania-2.5 you can set speaking pace numerically with speed, scale delivery intensity via Dual-CFG style_strength, and place natural expression tags right inside input.
- speed (0.7–1.4, default 1.0): continuous pace control; 0.85 clearly slower, 1.2 faster.
- style_strength (0.0–3.0, default 1.0): Dual-CFG style guidance strength; 1.3–1.8 makes the requested style stronger.
- Inline tags (inside input): [pause], [sigh], [laugh], [gasp]. Example: "[sigh] Anlıyorum, [pause] hemen kontrol ediyorum.".
## Ready styles (12 styles)
12 ready styles chosen by measurement for call centers and production apps: instead of writing an instruction, send one's id in style. Each maps to a native delivery profile; it is never translated and never delays stream start.
style | When |
support-warm | Everyday customer service: warm and friendly. |
support-calm | Complaints, waits, bad news: calm and reassuring. |
sales-energetic | Campaigns and offers: lively and upbeat. |
reception-smile | Greetings and bookings: bright and welcoming. |
apologetic | Delays, mistakes, apologies: sincere and sorry. |
empathetic | Patient calls, difficult news: gentle and understanding. |
slow | Older callers, numbers, addresses: much slower and clear. |
fast | Notices and disclaimers: much faster. |
whisper | Quiet settings, night-time notices: hushed and breathy. |
formal | Official notices and announcements: composed and professional. |
confident | Presentations and guidance: clear and assured. |
firm | Policies, warnings and important reminders: direct and steady. |
- Works with the built-in voices, saved voices and clones. Not with voice_description.
- It cannot be sent with instructions or a leading (…) (conflicting_fields). An unknown id is refused with unknown_style; the message lists the valid ids.
- On Alania-2.5 all 11 built-in voices are trained into the model, so all 12 styles shift pace, pitch and energy cleanly while preserving speaker identity (0% instruction leak, 0.51% CER).
GEThttps://voice.patientdesk.ai/v1/styles
curl
curl https://voice.patientdesk.ai/v1/audio/speech \
-H "Authorization: Bearer pd_live_..." \
-H "Content-Type: application/json" \
-d '{ "model": "alania-v2.5",
"voice": "alania2-f1",
"style": "support-warm",
"input": "Merhaba, Anadolu Sigorta’ya hoş geldiniz. Size nasıl yardımcı olabilirim?" }' \
--output karsilama.wav
Response
{
"object": "list",
"data": [
{ "id": "support-warm", "object": "style", "name": "Warm support",
"description": "Warm and friendly, for everyday customer service." },
{ "id": "support-calm", "object": "style", "name": "Calm support",
"description": "Calm and reassuring, for complaints, waits and bad news." },
{ "id": "sales-energetic", "object": "style", "name": "Energetic sales",
"description": "Lively and upbeat, for campaigns and offers." },
{ "id": "reception-smile", "object": "style", "name": "Smiling receptionist",
"description": "Bright and welcoming, for greetings and bookings." },
{ "id": "apologetic", "object": "style", "name": "Apologetic",
"description": "Sincere and sorry, for delays, mistakes and apologies." },
{ "id": "empathetic", "object": "style", "name": "Empathetic",
"description": "Gentle and understanding, for patient calls and difficult news." },
{ "id": "slow", "object": "style", "name": "Slow and clear",
"description": "Much slower and clear, for older callers, numbers and addresses." },
{ "id": "fast", "object": "style", "name": "Fast",
"description": "Much faster, for notices and disclaimers." },
{ "id": "whisper", "object": "style", "name": "Whisper",
"description": "Hushed and breathy, for quiet settings and night-time notices." },
{ "id": "formal", "object": "style", "name": "Formal",
"description": "Composed and professional, for official notices and announcements." },
{ "id": "confident", "object": "style", "name": "Confident",
"description": "Clear and assured, for presentations and guidance." },
{ "id": "firm", "object": "style", "name": "Firm",
"description": "Direct and steady, for policies, warnings and important reminders." }
]
}
## Instruction at the start of the text
Alania-2.5 and Alania-2 read a parenthesised phrase at the very start of input as the instruction. This helps with tools that can only send text.
curl
curl https://voice.patientdesk.ai/v1/audio/speech \
-H "Authorization: Bearer pd_live_..." \
-H "Content-Type: application/json" \
-d '{ "model": "alania-v2.5",
"voice": "alania2-m1",
"input": "(Fısıldayarak, alçak sesle) Bebek yeni uyudu, lütfen sessiz olalım." }' \
--output fisilti.wav
## With other fields
Together with | Result |
voice | The chosen built-in voice speaks as instructed. |
reference_audio | The cloned voice speaks as instructed. |
speed · style_strength | Combine cleanly with instructions and ready styles on Alania-2.5. |
voice_description | Not allowed (conflicting_fields): the description already says how the voice speaks. |
style | Not allowed (conflicting_fields): either a ready style or your own instruction. |
model: "alania-v1" | Not allowed (unsupported_field). |
