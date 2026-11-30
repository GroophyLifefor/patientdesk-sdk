# Alania-2.5’e geçiş
Alania-2.5 artık varsayılan model. Model belirtmeyen istekler Alania-2.5’e gider. Alania-2’de kalmak için model: "alania-v2", Alania-1’de kalmak için model: "alania-v1" gönderin.
## Ne değişti
| alania-v1 | alania-v2 | alania-v2.5 |
Varsayılan | Hayır (eski sürüm) | Hayır | Evet |
Örnekleme hızı | 24 kHz | 48 kHz | 48 kHz |
Sesler | alania | 11 yerleşik ses | 11 yerleşik ses (tümü modele eğitili) |
Türkçe üslup ve tarif | Yok | İngilizceye çevrilir | Doğrudan (çevirisiz, %0 sızıntı) |
Hız ve üslup gücü | Yok | Yok | speed (0.7–1.4) · style_strength (0–3) |
Türkçe-İngilizce geçiş | Yok | Temel | Doğal çift dilli |
Metin içi etiketler | Yok | Yok | [sigh], [laugh], [pause], [gasp] |
Sıkıştırılmış akış | Desteklenir | Desteklenir | mp3, opus, flac, aac |
temperature | 0–2.0, vars. 0.30 | 0.6–2.0, vars. 1.0 | 0.6–2.0, vars. 1.0 |
Fiyat | ₺0,75 · $0.015 / 1.000 kar. | Aynı | Aynı |
## İsteğiniz nereye gider
Gönderdiğiniz | Şimdi |
model yok, voice yok | Alania-2.5, alania2-f1, 48 kHz |
model yok, voice: "alania" | Alania-2.5, alania2-f1, 48 kHz |
model: "alania-v2" | Alania-2, değişiklik yok (LoRA profesyonel klonlar dahil) |
model yok, voice: "alania-v1" | Alania-1, değişiklik yok |
model: "alania-v1" | Alania-1, değişiklik yok |
model: "tts-1" (OpenAI adları) | Alania-2.5 |
## Alania-2 ya da Alania-1’de kalmak
Alania-2’ye sabitlemek için isteklerde model: "alania-v2" (WebSocket’te ?model=alania-v2), Alania-1’de kalmak için model: "alania-v1" (?model=alania-v1) gönderin.
curl https://voice.patientdesk.ai/v1/audio/speech \
-H "Authorization: Bearer pd_live_..." \
-H "Content-Type: application/json" \
-d '{ "model": "alania-v1", "input": "Merhaba, randevunuz onaylandı.", "voice": "alania" }' \
--output merhaba-v1.wav # audio/wav, 24 kHz mono
## Alania-2.5’ten yararlanmak
- model: "alania-v2.5" gönderin (veya model alanını boş bırakın). Tüm alania2-* ses kimlikleri ve 48 kHz çıktı aynıdır.
- Üslup ve ses tariflerini artık doğrudan Türkçe yazabilirsiniz; çeviri maliyeti ve gecikmesi yoktur.
- Konuşma hızı için speed (0.7–1.4), daha belirgin üslup için style_strength (0–3), 12 hazır stil (+formal, confident, firm) ve [sigh]/[laugh]/[pause] etiketlerini kullanın.
- Çok konuşmacılı sahneler için POST /v1/audio/dialogue, LLM token akışı için WebSocket text_delta / text_flush kullanın.
