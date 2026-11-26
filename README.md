# youtube-video-duyuru-botu
Youtube Video Yüklediğinizde Otomatik Olarak Discord'a Duyuru Gönderir

Satın Alım İçin Yada Detaylı Bİlgi İçin Discord : https://discord.gg/kYVNmcrWYm

# YouTube Log Bot (`discord.js`)

Belirtilen bir YouTube kanalının açık RSS beslemesini (`videos.xml`) düzenli olarak kontrol eden ve yeni bir video paylaşıldığında ayarlanan Discord metin kanalına Embed log gönderen bağımsız `discord.js` botudur.

## Özellikler

- **Tamamen Komut Tabanlı Yönetim:** Log kanalı, takip edilecek YouTube Kanal ID'si ve kontrol sıklığı `.env` yerine Discord slash komutlarıyla ayarlanır.
- **Sunucu Bazlı Kayıt:** Ayarlar `config.json`, son kontrol edilen video ve zaman bilgileri `state.json` dosyasında tutulur.
- **Spam Koruması:** Yeni bir kanal tanımlandığında veya ilk çalıştırmada mevcut son video referans alınır; eski videolara toplu log atılmaz.
- **Test ve Manuel Kontrol:** `/test-log` ile kanal yetkilerini ve Embed görünümünü anında test edebilir, `/kontrol` ile beklemeden RSS kontrolü tetikleyebilirsin.

## Proje Yapısı

```text
youtube-log-bot/
├── commands/
│   ├── aralik-ayarla.js
│   ├── ayarlar.js
│   ├── bot-durum.js
│   ├── kanal-ayarla.js
│   ├── durum.js
│   ├── kanal-ayarla.js
│   ├── aralik-ayarla.js
│   ├── durum.js
│   ├── son-video.js
│   ├── kontrol.js
│   ├── test-log.js
│   ├── yardim.js
│   ├── youtube-ayarla.js
├── services/
│   └── youtubeWatcher.js
│   ├── presence.js
├── utils/
└── commands.js
├── .env
├── config.json
├── state.json
├── deploy-commands.js
├── index.js
├── package.json
└── README.md
```

<img width="407" height="402" alt="image" src="https://github.com/user-attachments/assets/881a3a74-b04e-48c2-9eee-76c7ea71f8fb" />
<img width="508" height="336" alt="image" src="https://github.com/user-attachments/assets/0e872e0f-d7f8-4df0-8325-1cd342bfbaa8" />
<img width="522" height="72" alt="image" src="https://github.com/user-attachments/assets/eef096cb-9645-44c8-bee7-9d43f5623ba0" />
<img width="223" height="71" alt="image" src="https://github.com/user-attachments/assets/3a683dcf-4a8a-47b7-9243-eb5af0817ea6" />
<img width="407" height="402" alt="image" src="https://github.com/user-attachments/assets/80109d86-1f95-4934-a779-f4437ec95037" />

Ve Daha Fazlası Mevcut
