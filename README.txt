JARVIS MK IV — phone-friendly installable web app

CONTENTS
- index.html: the app
- manifest.json: installable app metadata
- sw.js: offline app-shell cache
- icons/: app icons

IMPORTANT
This is an installable web app (PWA), not a native APK. Chrome requires it to be hosted on HTTPS before it can be installed as an app. Opening index.html directly from Downloads will not enable PWA installation or service-worker caching.

PHONE-ONLY SETUP (GitHub Pages)
1. In Chrome, sign in to GitHub and create a new public repository named jarvis-stark.
2. Upload the files in this folder, preserving the icons folder. Upload index.html, manifest.json, sw.js, and both icon files.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
5. Wait for the Pages URL to appear. Open that HTTPS URL in Chrome on your phone.
6. Open Chrome's ⋮ menu and choose Install app or Add to Home screen.

VOICE
The app uses Android/browser text-to-speech for spoken replies. In Settings, choose an available English (United Kingdom) voice. Male voices depend on the speech engine and voices installed on the phone; the app cannot guarantee a specific male voice. Android settings for Text-to-speech output may offer additional voices.

AI
The app is NOT connected to an advanced AI model by default. Local mode only handles a few demo commands and transparently tells you when it cannot answer. To enable real AI, configure a secure HTTPS backend in Settings. Do not put an API key in index.html or share it in chat. A backend must accept POST JSON { "message": "...", "personality": "..." } and return JSON with a "reply", "response", or "message" field. A backend should enforce authentication, rate limits, and safe handling of user data.

DATA
Conversation history and notes are stored in browser localStorage on this device. Clearing browser site data may erase them. If an AI backend is configured, messages are sent to it.
