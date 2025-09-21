FluxTemp - Minimal Disposable Email Single-Page App (MVP)
===========================================================

What this zip contains
- index.html : main single-page UI
- style.css  : styles (modern dark gradient)
- app.js     : app logic using the 1secmail public API
- README.md  : this file

Features implemented (MVP)
- Generate random temporary email address (multiple domains via 1secmail)
- Refresh inbox (calls 1secmail API to list messages)
- View full message (text body shown, HTML stripped; attachments listed with download links)
- Delete individual messages (via 1secmail deleteMessage API)
- "New" button to generate a new random address
- Copy-to-clipboard button
- Basic OTP detection (looks for 4/5/6 digit codes in message text)

How to run locally (no server needed)
1. Unzip the folder.
2. Open `index.html` in your browser. The app makes requests to the public 1secmail API.
   - Note: Some browsers block `file://` XHR for CORS — if you see errors, run a simple static server:
     - Python 3: `python -m http.server 8000` then open http://localhost:8000
     - Or use any static-file server.

Next steps / recommended features to add
- Use a small backend proxy to avoid CORS issues and to add rate-limits & abuse control.
- Add attachment download handling (currently links are to the 1secmail API download endpoint).
- Add multi-tab inbox management and auto-expiration timers.
- Add SEO, analytics, and professional domain + hosting setup (Cloudflare Pages + Workers recommended).

API used
- 1secmail public API: https://www.1secmail.com/api/v1/ (no API key required for basic ops)

Notes & caveats
- This app uses a public disposable-email API. For production, consider a backend to manage rate limits, caching, abuse prevention, and to optionally self-host a mail server.
- Free TLDs or disposable services can be blocked by some websites; that is expected behavior for disposable email systems.

Enjoy! — FluxTemp MVP
