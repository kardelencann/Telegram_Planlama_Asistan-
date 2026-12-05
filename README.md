# Telegram Planlama Asistanı (n8n)

Telegram'a yazdığın, sesle söylediğin ya da fotoğrafını attığın mesajı Gemini ile çözümleyip **Google Calendar**, **Google Sheets** ve **Google Docs**'a işleyen bir n8n workflow'u.

Bu depo yalnızca workflow dosyasını (`Telegram_Planlama_Asistanı.json`) ve kurulum rehberini içerir. Kişisel ID'ler, e-posta ve credential bilgileri dosyadan temizlenmiştir, kurulumda kendi değerlerini gireceksin.

## Ne yapar?

Gelen mesaj Gemini'ye gönderilir ve şu kategorilere ayrılır:

| Kategori | Sonuç |
|---|---|
| Etkinlik | Google Calendar'a eklenir (süre belirtilmezse 60 dk) |
| Görev | Görev tablosuna (Google Sheets) satır olarak eklenir |
| Hatırlatma | Kişiye Google Calendar daveti olarak gönderilir (30 dk) |
| Fikir / karar / not | Günlük bir Google Docs dosyasına (`Günlük Notlar - yyyy-MM-dd`) yazılır |
| Soru ("bugün ne var?", "X'in görevleri") | Takvim ya da görev tablosundan okunup Telegram'dan yanıtlanır |

Koddan çıkan davranışlar:

- **Girdi türleri:** yazı, ses mesajı (Gemini ile yazıya çevrilir) ve fotoğraf (Gemini ile metne okunur).
- **Eksik bilgi:** tarih, saat ya da kişi eksikse Telegram'dan soru sorar. Cevap bir sonraki mesajda beklenir. Bekleyen soru 2 saat sonra geçersiz sayılır.
- **Onay:** hatırlatma, davetli etkinlik, fotoğraftan okunan etkinlik/görev ve düşük güvenli (0.6 altı) maddelerde önce "Onaylıyor musun? (evet / hayır)" diye sorar.
- **Tekrar önleme:** takvimde ya da tabloda zaten aynısı varsa tekrar eklemez.
- **Kişi listesi:** davet ve hatırlatma e-postaları yalnızca kişi listesi tablosundan alınır. Listede olmayan adres kullanılmaz.
- **Yetki:** yalnızca tanımladığın tek Telegram sohbetinden gelen mesajlara cevap verir.
- **Dil ve saat dilimi:** Türkçe çalışır, saat dilimi `Europe/Istanbul` olarak sabittir.

## Gereksinimler

- Çalışan bir n8n (aşağıda iki seçenek var). Workflow **Data Table** kullandığı için sürümün Data Table desteklemesi gerekir. n8n topluluk duyurusuna göre Data Table'lar v1.113.1'den itibaren hem Cloud'da hem self-hosted'da var.
- Telegram bot token'ı ([@BotFather](https://t.me/BotFather) ile oluşturulur)
- Google Gemini API anahtarı
- Google hesabı (Calendar, Sheets, Drive ve Docs için)

## 1. n8n kurulumu

### Seçenek A: n8n Cloud
[n8n.io](https://n8n.io) üzerinden hesap açıp doğrudan 2. adıma geç. Cloud ücretli bir aboneliktir.

### Seçenek B: Kendi bilgisayarında / sunucunda (ücretsiz)
n8n'in self-hosted topluluk sürümü, kişisel projeler ve kendi işin için ücretsiz kullanılabilir (Sustainable Use License). Bu lisans "fair-code" modelidir, OSI tanımına göre açık kaynak değildir. n8n'i başkalarına hizmet olarak sunmak lisans kapsamı dışındadır. Güncel koşullar için [n8n lisans SSS](https://docs.n8n.io/n8n-community-license/community-license/license-faq) sayfasına bak.

Docker ile hızlı başlangıç:

```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Ardından tarayıcıda `http://localhost:5678` adresini aç.

> **Telegram uyarısı:** Telegram Trigger, Telegram'ın erişebileceği herkese açık bir **HTTPS** adres ister. `localhost` bunun için yeterli değildir. Bilgisayarında çalıştırıyorsan bir tünel aracı (ngrok, Cloudflare Tunnel vb.) kullanıp n8n'e bu adresi `WEBHOOK_URL` ortam değişkeniyle tanıtman gerekir. Bu bölümü kendi kurulumunda doğrula.

## 2. Workflow'u içe aktar

1. n8n'de yeni bir workflow aç.
2. Sağ üstteki **⋯** menüsünden **Import from file** seç ve `Telegram_Planlama_Asistanı.json` dosyasını yükle.

## 3. Google Sheets tablolarını hazırla

İki ayrı tablo (Google Sheets) oluştur.

**Görev tablosu.** İlk satırdaki başlıklar birebir şöyle olmalı:

`Görev` · `Sorumlu` · `Son tarih` · `Öncelik` · `Kaynak cümle` · `Eklenme`

**Kişi listesi tablosu.** Proje, isim ve e-posta sütunları olmalı. Kod sütunları başlık adına göre bulur:

| Sütun | Başlıkta geçmesi gereken ifade |
|---|---|
| Proje | `proje` ya da `project` |
| İsim | `isim`, `ad soyad`, `name` ya da `kişi` |
| E-posta | `mail` ya da `posta` |

Örnek başlıklar: `Proje` · `İsim` · `E-posta`

## 4. Data Table'ı oluştur

n8n'de **Data tables** bölümünden `telegram_pending_questions` adında bir tablo oluştur ve dört **metin (string)** sütunu ekle:

`chat_id` · `original_text` · `question` · `missing_json`

Bu tablo, bota sorulan eksik bilgi sorularını ve onay bekleyen planı saklar.

## 5. Credential'ları oluştur

n8n'de **Credentials** bölümünden şunları ekle (JSON'daki isimlerle eşleşirler, ama içe aktardıktan sonra düğümlerde kendi credential'ını seçmen gerekir):

| Credential | Kullanıldığı yer |
|---|---|
| Telegram API | Trigger, dosya indirme, mesaj gönderme |
| Google Gemini (PaLM) API | Ses yazıya çevirme, fotoğraf okuma, ana analiz |
| Google Sheets OAuth2 | Görev ve kişi tabloları |
| Google Calendar OAuth2 | Etkinlik, hatırlatma ve ajanda |
| Google Drive OAuth2 | Günlük not dosyasını bulma |
| Google Docs OAuth2 | Günlük not dosyasını oluşturma ve yazma |

Google OAuth ayarları için [n8n dokümantasyonundaki](https://docs.n8n.io) Google credential rehberini izle.

## 6. Yer tutucuları kendi değerlerinle değiştir

Dosyadaki `YOUR_...` ifadeleri temizlik sırasında konan yer tutuculardır. İçe aktardıktan sonra şu düğümleri kontrol et:

| Düğüm | Yapılacak |
|---|---|
| **Allowed chat?** | `YOUR_TELEGRAM_CHAT_ID` yerine kendi Telegram sohbet ID'ni yaz (aşağıya bak) |
| **Telegram düğümleri** (Trigger, Download voice/photo, Send ... ) | Telegram credential'ını seç |
| **Transcribe voice, Read photo, HTTP Request** | Gemini credential'ını seç |
| **Read team contacts** | Kişi listesi tablosunu seç |
| **Save task to sheet, Read existing tasks, Read all tasks** | Görev tablosunu seç |
| **Add event to calendar, Send reminder invite, Get existing calendar items, Get agenda events** | Kendi takvimini seç. **Add event to calendar** düğümünde, davetli yoksa kullanılan varsayılan e-posta `your-email@example.com` olarak duruyor, bunu kendi adresinle değiştir |
| **Find / Create / Append daily note doc** | Drive ve Docs credential'larını seç |
| **Data Table düğümleri** (Find pending, Clear pending ..., Save ...) | `telegram_pending_questions` tablosunu seç |

**Sohbet ID'ni bulmak için:** Telegram Trigger düğümünü test et, bota bir mesaj yaz ve çıktıdaki `message.chat.id` değerini kullan.

**Gemini modelleri:** Workflow'da model adı üç yerde sabit yazılı: **Transcribe voice** (`gemini-3.1-flash-lite`), **Read photo** (`gemini-3.5-flash-lite`) ve **HTTP Request** düğümünün URL'i (`gemini-3.1-flash-lite`, ana analiz burada yapılır). Hesabında bu modeller yoksa üç yerde de kendi kullandığın modelle değiştir.

## 7. Çalıştır

1. Workflow'u kaydet ve sağ üstten **Active** yap. Telegram Trigger, workflow aktifken gelen mesajları dinler.
2. Telegram'da botuna bir mesaj yaz.

Denemek için başlangıç örnekleri (kendi isimlerinle uyarla):

- Bir etkinlik ve saati içeren yazılı mesaj
- Bir görev ve sorumlusunu içeren mesaj
- `Bugün ne var?`
- Bir kişiye hatırlatma isteyen mesaj (onay sorusu beklemelisin)

## Sorun giderme

- **Bot cevap vermiyor:** workflow aktif mi, `Allowed chat?` düğümündeki ID doğru mu, Telegram Trigger'ın webhook adresi HTTPS mi, kontrol et.
- **"Mesajını işleyemedim":** Gemini çağrısı ya da çıktı çözümlemesi hata verdi. Bu durumda Google servislerine hiçbir şey yazılmaz. n8n'de **Executions** bölümünden hatayı incele.
- **Kişi bulunamıyor:** kişi tablosundaki sütun başlıklarının yukarıdaki ifadeleri içerdiğini kontrol et.
