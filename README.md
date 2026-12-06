# 🛡️ AI Scam Shield: Detect, Explain & Prevent Digital Scams

Paste a suspicious SMS, WhatsApp message, email or link. Scam Shield scores the risk, **explains** which red flags it found, and tells you how to **prevent** harm. It also lists Indian reporting channels (1930, cybercrime.gov.in).

**Live demo:** _add your deployed link here_

## Features
- Risk score (0–100) with a clear verdict
- Detects: OTP/PIN requests, fake KYC, digital-arrest threats, lottery/prize bait, job and loan fee scams, UPI collect/QR tricks, remote-access apps, fake investments, shortened/lookalike links
- Plain-language explanation for each red flag
- Prevention steps and reporting links
- 100% client-side: no data leaves the browser
- Single file, no build step, light/dark theme

## Run locally
Open `index.html` in a browser.

## Deploy
**GitHub Pages:** Settings → Pages → Branch `main` / root → Save.
**Netlify / Vercel:** drag and drop the folder, or import the repo.

## How it works
`index.html` holds a rule engine (regex patterns with weights) plus URL heuristics. To extend it, add an entry to the `R` array.

## Roadmap
- LLM-powered explanations through a backend proxy
- Tamil, Hindi and other language support
- Screenshot (OCR) scanning

## Disclaimer
Heuristic tool. A low score does not guarantee safety. Always verify through official channels.

## License
MIT
