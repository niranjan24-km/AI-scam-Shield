<div align="center">

# 🛡️ AI Scam Shield

### Detect, Explain & Prevent Digital Scams

Paste a suspicious SMS, WhatsApp message, email or link and get an instant risk score, a plain-language explanation of the red flags, and clear steps to stay safe.

[**🔗 Live Demo**](https://YOUR-USERNAME.github.io/ai-scam-shield/) · [Report a Bug](https://github.com/YOUR-USERNAME/ai-scam-shield/issues) · [Request a Feature](https://github.com/YOUR-USERNAME/ai-scam-shield/issues)

![License](https://img.shields.io/badge/license-MIT-green)
![Made with](https://img.shields.io/badge/made%20with-HTML%20%2B%20JS-blue)
![Privacy](https://img.shields.io/badge/privacy-100%25%20client--side-brightgreen)

</div>

---

## 📌 The Problem

Digital fraud in India is rising fast: fake KYC alerts, "digital arrest" calls, UPI collect-request tricks, fake job offers and lottery messages. Victims often realise it only after money is gone, and most people can't tell *why* a message is dangerous.

## 💡 The Solution

**AI Scam Shield** works in three steps:

| Step | What it does |
|------|--------------|
| **Detect** | Scans the message and any links for known scam patterns and gives a 0–100 risk score |
| **Explain** | Shows each red flag found and why it is dangerous, in simple language |
| **Prevent** | Gives specific actions to take now and the official channels to report to (1930, cybercrime.gov.in) |

## ✨ Features

- 🎯 Risk meter with verdicts: Safe patterns / Low / Suspicious / High risk
- 🔍 Detects 10+ scam categories (see below)
- 🔗 Link analysis: URL shorteners, suspicious domain endings, raw IP links, non-HTTPS, brand-imitating domains
- 📖 Plain-language explanation for every flag
- 🛑 Personalised prevention steps
- 🇮🇳 India-specific reporting help (1930 helpline, cybercrime.gov.in, Sanchar Saathi)
- 🔒 **Privacy first:** everything runs in your browser, nothing is uploaded or stored
- 🌗 Light and dark mode, mobile friendly
- ⚡ Single file, no build step, no dependencies

## 🚨 Scams Detected

| Category | Example signal |
|----------|----------------|
| OTP / PIN / CVV theft | "Share the OTP received" |
| Fake KYC & account block | "Account blocked today, update KYC" |
| Digital arrest / authority impersonation | "CBI officer… stay on video call" |
| Lottery & prize bait | "You have won ₹25,00,000" |
| Job / loan fee scams | "Pay registration fee", "like videos and earn" |
| UPI collect & QR tricks | "Scan QR to receive money" |
| Remote-access / APK installs | AnyDesk, TeamViewer, `.apk` files |
| Fake investments | "Guaranteed returns", "double your money" |
| Family-emergency & romance bait | "I'm in trouble, send money" |
| Malicious links | `bit.ly`, `.xyz`, IP addresses, lookalike bank domains |

## 🖼️ Screenshots

> Add screenshots here after deployment, e.g. `![Home](screenshots/home.png)`

## 🚀 Getting Started

### Run locally
```bash
git clone https://github.com/YOUR-USERNAME/ai-scam-shield.git
cd ai-scam-shield
# open index.html in any browser
```

### Deploy for free (GitHub Pages)
1. Push the repo to GitHub (public).
2. Go to **Settings → Pages**.
3. Set **Branch: `main`**, **Folder: `/ (root)`**, then **Save**.
4. Your site goes live at `https://YOUR-USERNAME.github.io/ai-scam-shield/`.

Netlify and Vercel also work: import the repo or drag and drop the folder.

## 🧠 How It Works

1. A rule engine in `index.html` holds weighted regex patterns, one per scam category.
2. Each match adds to the risk score (capped at 100) and attaches a plain-language explanation and prevention tip.
3. A separate URL analyser checks every link for shorteners, risky domain endings, raw IPs, missing HTTPS and brand-lookalike patterns.
4. The result is rendered as a verdict, a meter, a list of flags and an action checklist.

To add a new scam type, append an entry to the `R` array in `index.html`:

```js
{k:"Name of the flag", w:20, re:/pattern/i, why:"Why it is dangerous", tip:"What to do"}
```

## 🗂️ Project Structure

```
ai-scam-shield/
├── index.html   # entire app: UI, styles and detection engine
├── README.md
└── LICENSE
```

## 🛣️ Roadmap

- [ ] LLM-powered explanations through a secure backend proxy
- [ ] Tamil, Hindi and other regional-language support
- [ ] Screenshot scanning with OCR
- [ ] Browser extension for WhatsApp Web and Gmail
- [ ] Community-reported scam number and link database

## 🤝 Contributing

Contributions are welcome. Fork the repo, create a branch, add or improve a detection rule, and open a pull request. Please include a sample message that triggers the new rule.

## ⚠️ Disclaimer

AI Scam Shield is a heuristic, educational tool. A low score does **not** guarantee a message is safe, and a high score is not legal proof of fraud. Always verify through official apps and phone numbers. **If you have lost money, call 1930 immediately and report at [cybercrime.gov.in](https://cybercrime.gov.in).**

## 📄 License

Released under the [MIT License](LICENSE).

## 👤 Author

Built by **YOUR NAME** · [GitHub](https://github.com/YOUR-USERNAME) · [LinkedIn](https://linkedin.com/in/YOUR-PROFILE)
