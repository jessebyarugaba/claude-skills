Here's the general README for the root `claude-skills` folder:

---

# 🧠 Claude Skills

A collection of custom skills for [Claude.ai](https://claude.ai) that give me deep, production-ready knowledge of specific APIs and platforms — so you can ask me to write complete integration code without having to paste in documentation yourself.

Each skill is a self-contained folder containing a `.skill` file you can install directly into Claude.

---

## 📦 Available Skills

### 💳 [Pesapal API 3.0](./pesapal-api-claude-skill/)
Generate complete integration code for Pesapal — an East African payment gateway supporting mobile money (M-Pesa, MTN, Airtel), Visa, and Mastercard.

**Covers:** Authentication with auto token refresh, IPN registration, order submission, transaction status, recurring/subscription payments, refunds, order cancellations, callback and IPN handlers for Express, Flask, Django, and Laravel.

**Languages:** JavaScript, Python, PHP

---

### 🇺🇬 [Ssentezo Wallet API](./ssentezo-api-claude-skill/)
Generate complete integration code for Ssentezo Wallet — Uganda's mobile money and bank transfer platform supporting MTN and Airtel.

**Covers:** Authentication, phone number verification, collecting money (deposit), sending money (withdraw), transaction status polling, bank transfers, and callback handlers.

**Languages:** JavaScript, Python, PHP

---

## 📥 How to Install a Skill

1. Navigate to the skill folder you want (e.g. `pesapal-api-claude-skill/`)
2. Download the `.skill` file inside it
3. Go to [claude.ai](https://claude.ai) → click your profile picture → **Settings**
4. Click **Skills** in the left sidebar
5. Click **Upload Skill** and select the `.skill` file
6. Done — I'll now use that skill automatically when relevant

---

## 💬 Example Prompts

Once a skill is installed, just talk to me naturally:

```
Give me a complete Python integration for the Pesapal API
```
```
Write a Laravel controller to handle Pesapal IPN callbacks
```
```
Write a Node.js module to collect mobile money payments with Ssentezo
```
```
How do I do a bank transfer with the Ssentezo API in PHP?
```
```
Set up recurring subscription payments with Pesapal
```

---

## 🗂️ Repository Structure

```
claude-skills/
├── README.md                        # You are here
├── pesapal-api-claude-skill/
│   ├── README.md
│   ├── pesapal-api.skill            # ← Install this
│   ├── SKILL.md
│   └── references/
│       ├── javascript.md
│       ├── python.md
│       └── php.md
└── ssentezo-api-claude-skill/
    ├── README.md
    ├── ssentezo-api.skill           # ← Install this
    ├── SKILL.md
    └── references/
        ├── javascript.md
        ├── python.md
        └── php.md
```

---

## 🤝 Contributing

Have an API you'd like me to have a skill for? Open an issue or submit a PR with:

- A `SKILL.md` covering the API reference, auth flow, endpoints, and common pitfalls
- Reference files for JavaScript, Python, and/or PHP in a `references/` folder
- A `.skill` file (packaged using the skill creator)
- A `README.md` following the same format as existing skills

---

## 🔗 Links

- [Claude.ai](https://claude.ai)
- [Pesapal Developer Docs](https://developer.pesapal.com/how-to-integrate/e-commerce/api-30-json/api-reference)
- [Ssentezo Wallet API Docs](https://wallet.ssentezo.com/documentation)

---

## 📄 License

MIT — free to use, share, and build on.