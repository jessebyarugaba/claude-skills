Here's the Pesapal README:

---

# 💳 Pesapal API 3.0 — Claude Skill

A Claude skill that gives me the ability to generate complete, production-ready integration code for the [Pesapal API 3.0](https://developer.pesapal.com/how-to-integrate/e-commerce/api-30-json/api-reference) — an East African payment gateway supporting mobile money (M-Pesa, MTN, Airtel), Visa, and Mastercard.

Once installed, I can write full integration modules for **JavaScript**, **Python**, and **PHP** — including automatic token refresh, IPN registration and handling, recurring/subscription payments, refunds, order cancellations, and framework-specific callback handlers.

---

## ✨ What I Can Do With This Skill

- Generate a **complete Pesapal client class** in JavaScript, Python, or PHP
- Handle **automatic token refresh** — tokens expire every 5 minutes; I manage this transparently
- Write code to **register IPN URLs** and retrieve your `notification_id`
- Write code to **submit payment orders** and get redirect URLs for the hosted payment page
- Write code to **check transaction status** from callback and IPN handlers
- Write **IPN endpoint handlers** for Express, Flask, Django, Laravel, and more
- Write **callback page handlers** that redirect customers to your results page
- Set up **recurring / subscription payments** with pre-filled frequency and date range
- Write **refund requests** and **order cancellations**
- Explain the full **integration flow** step by step

---

## 📥 Installation

### Step 1 — Download the skill file

Download **`pesapal-api.skill`** from this repository.

> Click the file → then click the **Download** button (or the ⬇️ raw icon).

### Step 2 — Open Claude Settings

Go to [claude.ai](https://claude.ai) and click your profile picture → **Settings**.

### Step 3 — Navigate to Skills

In the left sidebar, click **Skills**.

### Step 4 — Upload the skill

Click **Upload Skill** (or the `+` button), then select the `pesapal-api.skill` file you downloaded.

### Step 5 — You're ready!

That's it. I'll now automatically use this skill whenever you ask me to write Pesapal API code.

---

## 💬 Example Prompts

Once the skill is installed, try asking me things like:

```
Give me a complete Python integration for the Pesapal API
```
```
Write a Node.js module to accept Pesapal payments with IPN handling
```
```
How do I handle Pesapal callbacks and IPN in Laravel?
```
```
Set up recurring subscription payments with Pesapal in PHP
```
```
Write code to check Pesapal transaction status and process refunds
```

---

## 🔑 Getting Your API Credentials

- **Live account:** Register at [pesapal.com/dashboard/account/register](https://www.pesapal.com/dashboard/account/register) — credentials sent to your email
- **Sandbox credentials:** Download from [developer.pesapal.com/api3-demo-keys.txt](https://developer.pesapal.com/api3-demo-keys.txt)

---

## 🔄 Integration Flow

Understanding this flow is key to a correct integration:

1. **Authenticate** → get Bearer token (valid 5 minutes, auto-refreshed)
2. **Register IPN URL** → get `notification_id` (do once, store it)
3. **Submit Order** → pass `notification_id`, receive `redirect_url` + `order_tracking_id`
4. **Redirect customer** to `redirect_url` (or embed as iframe)
5. **Customer pays** on Pesapal's hosted page
6. **Callback fires** → your `callback_url` gets `OrderTrackingId` + `OrderMerchantReference`
7. **IPN fires** → your IPN URL gets the same params
8. **Call GetTransactionStatus** using `OrderTrackingId` — callback/IPN do NOT include payment status
9. **Respond to IPN** with `{"orderNotificationType":"IPNCHANGE","orderTrackingId":"...","status":200}`

---

## 🗂️ What's Inside the Skill

```
pesapal-api-claude-skill/
├── SKILL.md                     # Core skill — full API reference, flow, constraints
├── pesapal-api.skill            # Installable skill file
└── references/
    ├── javascript.md            # Full ES module + Express IPN/callback handlers
    ├── python.md                # Full Python class + Flask/Django handlers
    └── php.md                   # Full PHP class + Laravel handlers
```

---

## 📋 Supported Endpoints

| Endpoint | What It Does |
|---|---|
| `POST /api/Auth/RequestToken` | Get Bearer token (5-min expiry) |
| `POST /api/URLSetup/RegisterIPN` | Register IPN callback URL |
| `GET /api/URLSetup/GetIpnList` | List registered IPN URLs |
| `POST /api/Transactions/SubmitOrderRequest` | Create order → get redirect URL |
| `GET /api/Transactions/GetTransactionStatus` | Check payment status |
| `POST /api/Transactions/RefundRequest` | Request refund |
| `POST /api/Transactions/CancelOrder` | Cancel pending/failed order |

---

## 🔗 Links

- [Pesapal API 3.0 Documentation](https://developer.pesapal.com/how-to-integrate/e-commerce/api-30-json/api-reference)
- [Postman Collection](https://documenter.getpostman.com/view/6715320/UyxepTv1)
- [Claude.ai](https://claude.ai)

---

## 📄 License

MIT — feel free to share, fork, and improve.