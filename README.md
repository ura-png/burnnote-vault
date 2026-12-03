# BurnNote — Zero-Knowledge Self-Destructing Notes & Encrypted .env Sharing

Live web app: **https://burnnote-vault.vercel.app/**

BurnNote is a zero-knowledge, client-side encrypted web application for sharing one-time self-destructing notes, passwords, API keys, `.env` files, and encrypted attachments up to 250 MB.

## Direct Links
- **Create a Self-Destructing Secret:** https://burnnote-vault.vercel.app/
- **Trust & Live Verification Center (interactive offline crypto sandbox):** https://burnnote-vault.vercel.app/trust
- **Compare BurnNote vs Privnote vs OneTimeSecret:** https://burnnote-vault.vercel.app/compare
- **Security Guides (.env, Split-Key 2FA, Client Secret Requests):** https://burnnote-vault.vercel.app/guides
- **Privacy Policy & Transparent Cookie Inventory:** https://burnnote-vault.vercel.app/privacy

## Why BurnNote?
- **True Client-Side Zero-Knowledge (`v4` AES-256-GCM + AAD):** Encryption runs strictly inside your browser via the native Web Crypto API. The 256-bit key stays in the URL `#key=` fragment (RFC 3986) and never touches our servers.
- **Length-Hiding Padding (`512B+`):** Masks exact password/PIN length from network and database observers.
- **Shield Gate & Bot Protection:** Telegram, Slack, and Discord link previews never accidentally burn your secret.
- **Two-Channel Split-Key 2FA:** Send the keyless link over one channel and the 256-bit key over another.
- **Encrypted File Attachments (`BNF4`):** Client-side binary encryption up to 50 MB (Pro) and 250 MB (Enterprise).
- **Verifiable, Not Blind Trust:** Test encryption offline or decrypt the live sandbox payload in DevTools Console using pure vanilla WebCrypto at https://burnnote-vault.vercel.app/trust.
