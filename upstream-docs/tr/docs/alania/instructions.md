# Konuşma üslubu
instructions alanıyla yerleşik sese nasıl konuşacağını doğrudan Türkçe ya da İngilizce söyleyin, 12 hazır stilden seçin veya speed ve metin içi etiketlerle ritmi ayarlayın.
Python ve Node OpenAI SDK’larında instructions doğrudan bir argümandır; ek bir ayar gerekmez.
curl https://voice.patientdesk.ai/v1/audio/speech \
-H "Authorization: Bearer pd_live_..." \
-H "Content-Type: application/json" \
-d '{ "model": "alania-v2.5",
"input": "Randevunuz yarın saat 14:05 için oluşturuldu.",
"voice": "alania2-f1",
"instructions": "Sıcak ve sakin bir tonla konuşan kadın.",
"speed": 1.0 }' \
--output randevu.wav
Talimatla okunan örnekler
-
-
## Talimat yazmak
- Doğrudan Türkçe ya da İngilizce yazın: Alania-2.5 talimatı herhangi bir çeviri servisine göndermeden, kendi sunucularımızda doğrudan işler ve akışın başını bekletmez.
- Söyleyişi somut tarif edin: hız, ses yüksekliği, perde, duygu ve ton (“Sıcak ve samimi bir tonla konuşan kadın.”, “Fısıldayarak, çok alçak sesle.”, “Resmî ve net bir spiker gibi.”).
- En fazla 200 karakter. Parantez içeremez.
- Talimatın etkisini artırmak ya da yumuşatmak için Alania-2.5’te style_strength (0.0–3.0, varsayılan 1.0) gönderebilirsiniz.
- Önceki alania-v2 modelini kullanıyorsanız Türkçe veya uzun talimatlar modele gitmeden önce kısa İngilizce tarife çevrilir ve 40 karakterden uzun talimatlar akışın başına ~0,4 s ekleyebilir.
Örnek talimat | Ne zaman |
Fısıldayarak, alçak sesle. | Sessiz ortamlar, gece bildirimleri |
Sıcak, sakin ve güven veren bir tonla. | Hasta aramaları, destek ve sonuç bildirimleri |
Yavaş, tane tane ve net konuşan kadın. | Randevu hatırlatmaları, adres ve numaralar |
Neşeli ve enerjik bir tonda. | Karşılama mesajları ve kampanyalar |
Resmî ve ciddi bir haber spikeri gibi. | Kurumsal ve resmî duyurular |
Whisper softly. | İngilizce talimatlar da doğrudan çalışır |
## Hız kontrolü, üslup gücü ve metin içi etiketler
Alania-2.5’te konuşma hızını talimatla tahmin etmek yerine speed parametresiyle sayısal olarak ayarlayabilir, Dual-CFG style_strength ile üslubun şiddetini belirleyebilir ve metin içine doğal ifade etiketleri yerleştirebilirsiniz.
- speed (0.7–1.4, varsayılan 1.0): sürekli hız ayarı; 0.85 belirgin yavaş, 1.2 hızlı.
- style_strength (0.0–3.0, varsayılan 1.0): üslup yönlendirme şiddeti; 1.3–1.8 aralığı daha belirgin bir üslup verir.
- Metin içi etiketler (input içinde): [pause] (doğal duraklama), [sigh] (iç çekme), [laugh] (gülme), [gasp] (nefes alma). Örnek: "[sigh] Anlıyorum, [pause] hemen kontrol ediyorum.".
## Hazır stiller (12 stil)
Çağrı merkezleri ve kurumsal kullanım için ölçerek seçtiğimiz 12 hazır stil: talimat yazmak yerine style alanına birinin kimliğini gönderin. Her stil, modelin doğrudan tanıdığı bir söyleyiş profiline karşılık gelir; çevrilmez ve akışın başını bekletmez.
style | Ne zaman |
support-warm | Günlük müşteri hizmetleri: sıcak ve güler yüzlü. |
support-calm | Şikâyet, bekleme, kötü haber: sakin ve güven veren. |
sales-energetic | Kampanya ve teklifler: canlı ve coşkulu. |
reception-smile | Karşılama ve rezervasyon: parlak ve davetkâr. |
apologetic | Gecikme, hata, özür: samimi ve mahcup. |
empathetic | Hasta aramaları, zor haberler: şefkatli ve anlayışlı. |
slow | Yaşlı arayanlar, numaralar, adresler: belirgin biçimde yavaş ve net. |
fast | Bilgilendirme ve yasal metinler: belirgin biçimde hızlı. |
whisper | Sessiz ortamlar, gece bildirimleri: alçak sesle, fısıldayarak. |
formal | Kurumsal duyurular ve bildirimler: düzgün, ölçülü ve profesyonel. |
confident | Sunumlar ve yönlendirmeler: net, kararlı ve güven veren. |
firm | Kurallar, uyarılar ve önemli hatırlatmalar: ciddi ve kararlı. |
- Yerleşik seslerle, kayıtlı seslerle ve klonlarla çalışır. voice_description ile kullanılamaz.
- instructions ya da baştaki (…) ile birlikte gönderilemez (conflicting_fields). Bilinmeyen bir kimlik unknown_style ile reddedilir; mesaj geçerli kimlikleri listeler.
- Alania-2.5’te 11 yerleşik sesin tamamı modele eğitili olduğundan, 12 hazır stilin hepsi hız, perde ve enerjiyi istenen yönde değiştirirken sesin kendi tınısını korur (0% talimat sızıntısı, 0,51% CER).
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
Yanıt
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
## Metnin başında talimat
Alania-2.5 ve Alania-2, input alanının başındaki parantezli ifadeyi talimat olarak okur. Bu, yalnızca metin gönderebilen araçlarda işe yarar.
curl
curl https://voice.patientdesk.ai/v1/audio/speech \
-H "Authorization: Bearer pd_live_..." \
-H "Content-Type: application/json" \
-d '{ "model": "alania-v2.5",
"voice": "alania2-m1",
"input": "(Fısıldayarak, alçak sesle) Bebek yeni uyudu, lütfen sessiz olalım." }' \
--output fisilti.wav
## Diğer alanlarla
Birlikte | Sonuç |
voice | Seçilen yerleşik ses, talimata göre konuşur. |
reference_audio | Klonlanan ses talimata göre konuşur. |
speed · style_strength | Alania-2.5’te talimat ve hazır stillerle birlikte çalışır. |
voice_description | İzin verilmez (conflicting_fields): tarif zaten nasıl konuşacağını anlatır. |
style | İzin verilmez (conflicting_fields): ya hazır bir stil ya da kendi talimatınız. |
model: "alania-v1" | İzin verilmez (unsupported_field). |
