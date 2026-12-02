# Life in UK - Prep Hub

Password-protected study hub: https://lalit4241.github.io/life-in-uk-prep/

Everything (study content and the app itself) in `index.html` is encrypted with AES-256-GCM (content key wrapped per access code with PBKDF2-SHA256, 100,000 iterations) and is only decrypted in the browser after a valid access code is entered. Only the sign-in screen is visible without a code.

Unofficial study aid — not affiliated with the Home Office or TSO.
