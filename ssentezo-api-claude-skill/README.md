# 🇺🇬 Ssentezo Wallet API — Claude Skill

A Claude skill that gives me the ability to generate complete, production-ready integration code for the [Ssentezo Wallet API](https://wallet.ssentezo.com/documentation) — Uganda's mobile money and bank transfer platform.

Once installed, I can write full integration modules for **JavaScript**, **Python**, and **PHP** — including error handling, retry logic, callback endpoints, and transaction polling — just by asking me.

---

## ✨ What I Can Do With This Skill

- Generate a **complete Ssentezo client class** in JavaScript, Python, or PHP
- Write code to **collect money** (deposit) from mobile money accounts
- Write code to **send money** (withdraw) to mobile money accounts
- Write code to **verify phone numbers** before transacting
- Write code to **check transaction status** or poll until it resolves
- Write code to **transfer to bank accounts** (push-to-bank)
- Write **callback endpoint handlers** for Express, Flask, Django, Laravel, and more
- Switch between **sandbox and live environments**
- Follow all Ssentezo **best practices** (unique references, phone format, amount constraints, rate limit backoff)

---

## 📥 Installation

### Step 1 — Download the skill file

Download **[`ssentezo-api.skill`](./ssentezo-api.skill)** from this repository.

> Click the file above → then click the **Download** button (or the ⬇️ raw icon).

### Step 2 — Open Claude Settings

Go to [claude.ai](https://claude.ai) and click your profile picture → **Settings**.

### Step 3 — Navigate to Skills

In the left sidebar, click **Skills**.

### Step 4 — Upload the skill

Click **Upload Skill** (or the `+` button), then select the `ssentezo-api.skill` file you downloaded.

### Step 5 — You're ready!

That's it. I'll now automatically use this skill whenever you ask me to write Ssentezo API code.

---

## 💬 Example Prompts

Once the skill is installed, try asking me things like:

```
Give me a complete Python integration for the Ssentezo API
```

```
Write a JavaScript module to collect mobile money payments using Ssentezo
```

```
How do I handle Ssentezo callbacks in Laravel?
```

```
Write PHP code to do a bank transfer with Ssentezo
```

```
Set up a full Ssentezo client in Node.js with sandbox mode
```

---

## 🔑 Getting Your API Credentials

1. Register at [wallet.ssentezo.com/merchants/sign-up](https://wallet.ssentezo.com/merchants/sign-up) (live) or [devwallet.ssentezo.com/merchants/sign-up](https://devwallet.ssentezo.com/merchants/sign-up) (sandbox)
2. Log in and navigate to **API Access** in your dashboard
3. Generate your `apiUser` and `apiKey`

---

## 🗂️ What's Inside the Skill

```
ssentezo-api/
├── SKILL.md                     # Core skill — API reference, endpoints, best practices
└── references/
    ├── javascript.md            # Full ES module with usage examples + Express callbacks
    ├── python.md                # Full Python class + Flask/Django callback examples
    └── php.md                   # Full PHP class + Laravel callback examples
```

---

## 📋 Supported Endpoints

| Endpoint | What It Does |
|---|---|
| `POST /api/acc_balance` | Check wallet balance |
| `POST /api/msisdn-verification` | Verify phone number owner |
| `POST /api/withdraw` | Send money to mobile money |
| `POST /api/deposit` | Collect money from mobile money |
| `POST /api/get_status/{ref}` | Check transaction status |
| `POST /api/push-to-bank/get-banks` | List supported banks |
| `POST /api/push-to-bank/request-bank-transfer` | Transfer to bank account |
| `POST /api/push-to-bank/check-bank-transfer-status` | Check bank transfer status |

---

## 🔗 Links

- [Ssentezo Wallet API Documentation](https://wallet.ssentezo.com/documentation)
- [Claude.ai](https://claude.ai)
- [What are Claude Skills?](https://support.claude.ai)

---

## 📄 License

MIT — feel free to share, fork, and improve.