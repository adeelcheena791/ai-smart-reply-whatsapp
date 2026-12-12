# AI Smart Reply for WhatsApp Web

A Chrome extension (Manifest V3) that reads the open WhatsApp Web chat and suggests replies using Google Gemini.

## How it works

```
content.js      reads messages from the WhatsApp Web page
     |
background.js   service worker: caching, retries, model fallback, calls the Gemini API
     |
content.js      shows the suggested replies in WhatsApp Web
```

There is no separate server: the extension calls Gemini directly with your own API key.

## Install

1. Clone or download this repository.
2. Open `chrome://extensions/` and turn on **Developer mode**.
3. Click **Load unpacked** and select the project folder.
4. Click the extension icon, paste your Gemini API key and save. Get a key at https://aistudio.google.com/app/apikey
5. Open https://web.whatsapp.com and open a chat.

## Project structure

```
ai-smart-reply-whatsapp/
├── manifest.json
├── background.js
├── content.js
├── popup/      settings page: API key, tone, on/off
└── styles/     styles added to WhatsApp Web
```

## Privacy

- Chat messages used for suggestions are sent to the Google Gemini API.
- Your API key is kept in Chrome's synced storage, not in the code.

## Known limitations

- WhatsApp Web changes its page structure without notice, which can break message reading.
- Gemini rate limits apply to your key.

## Author

Muhammad Adeel, Software Engineering, Zhengzhou University
