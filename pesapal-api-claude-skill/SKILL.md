---
name: pesapal-api
description: Generate complete, production-ready integration code for the Pesapal API 3.0 — an East African payment gateway supporting mobile money (M-Pesa, MTN, Airtel), Visa, and Mastercard. Use this skill whenever the user mentions Pesapal, or asks to integrate card payments, mobile money, recurring/subscription payments, refunds, order cancellations, or IPN (Instant Payment Notification) webhooks using Pesapal. Trigger for any request involving Pesapal API code in JavaScript, Python, or PHP — including full client classes, IPN handlers, token management, recurring payment setup, and callback/webhook handling. Also trigger when the user asks about Pesapal environments (sandbox vs live), authentication flow, IPN registration, or best practices for Pesapal integration.
---

# Pesapal API 3.0 Skill

Generate complete, production-ready integration code for the Pesapal Payment Gateway API 3.0.

## API Overview

Pesapal is a payment gateway supporting card (Visa/Mastercard) and mobile money (M-Pesa, MTN, Airtel, TIGO etc.) across East Africa. It uses a hosted payment page (iframe or redirect) model — you submit an order and redirect the customer to Pesapal's payment UI.

### Environments

| Environment | Base URL |
|---|---|
| **Sandbox** | `https://cybqa.pesapal.com/pesapalv3` |
| **Live** | `https://pay.pesapal.com/v3` |

### Authentication — CRITICAL

Pesapal uses **Bearer Token auth**. Tokens are generated per-request using `consumer_key` + `consumer_secret` and **expire after 5 minutes**. Every integration MUST handle token refresh automatically — never cache tokens longer than 4 minutes.

Credentials:
- **Live:** Sent to merchant email on account creation at [pesapal.com/dashboard/account/register](https://www.pesapal.com/dashboard/account/register)
- **Sandbox:** Download from [developer.pesapal.com/api3-demo-keys.txt](https://developer.pesapal.com/api3-demo-keys.txt)

### Error Format

```json
{
  "error": {
    "type": "error_type",
    "code": "response_code",
    "message": "Detailed error message goes here.."
  }
}
```

---

## Endpoints Reference

| Endpoint | Method | Description |
|---|---|---|
| `/api/Auth/RequestToken` | POST | Get Bearer token (expires 5 min) |
| `/api/URLSetup/RegisterIPN` | POST | Register IPN callback URL |
| `/api/URLSetup/GetIpnList` | GET | List all registered IPN URLs |
| `/api/Transactions/SubmitOrderRequest` | POST | Create payment order → get redirect URL |
| `/api/Transactions/GetTransactionStatus?orderTrackingId=X` | GET | Check payment status |
| `/api/Transactions/RefundRequest` | POST | Request a refund |
| `/api/Transactions/CancelOrder` | POST | Cancel pending/failed order |

---

## Integration Flow — MUST follow this order

1. **Authenticate** → get Bearer token
2. **Register IPN URL** → get `ipn_id` / `notification_id` (do this ONCE, store the `ipn_id`)
3. **Submit Order Request** → pass `notification_id`, get `redirect_url` + `order_tracking_id`
4. **Redirect customer** to `redirect_url` (or embed as iframe)
5. **Customer pays** on Pesapal's hosted page
6. **Callback fires** → your `callback_url` is called with `OrderTrackingId`, `OrderMerchantReference`, `OrderNotificationType=CALLBACKURL`
7. **IPN fires** → your IPN URL is called with same params but `OrderNotificationType=IPNCHANGE`
8. **Call GetTransactionStatus** using `OrderTrackingId` from step 6/7 — callback and IPN do NOT include payment status for security
9. **Respond to IPN** with JSON: `{"orderNotificationType":"IPNCHANGE","orderTrackingId":"...","orderMerchantReference":"...","status":200}`

---

## Key Constraints & Rules

### Order ID (`id` field)
- Must be **unique per order** — never reuse
- Max 50 characters
- Allowed: alphanumeric, `-`, `_`, `.`, `:`
- NOT allowed: spaces, `@`, `#`, `$`, `%`, `&`, `/`, `\`, `?`, `=`

### Billing Address
- Either `email_address` OR `phone_number` is required (both optional if the other is present)
- `country_code` is 2-char ISO 3166-1 (e.g. `UG`, `KE`, `TZ`)
- `state` max 3 characters

### IPN URL
- Must be **publicly accessible**
- Must respond within a reasonable time
- Do NOT require authentication on IPN endpoints (Pesapal cannot send auth headers)
- Whitelist domain `pesapal.com` if you have strict firewall rules (do NOT whitelist by IP — it changes)

### Token
- Expires in **5 minutes**
- Always refresh before each API call or implement auto-refresh with a 4-minute buffer
- Never hardcode tokens

### Refund Constraints
- Only COMPLETED payments can be refunded
- Cards: partial or full refund allowed
- Mobile money: full refund only
- Only one refund per payment
- Refunded in original currency

### Cancellation Constraints
- Only FAILED or PENDING orders can be cancelled
- Only one cancellation request per order
- Cannot cancel COMPLETED payments (use refund instead)

---

## Transaction Status Codes

| status_code | payment_status_description |
|---|---|
| 0 | INVALID |
| 1 | COMPLETED |
| 2 | FAILED |
| 3 | REVERSED |

---

## Recurring Payments

Add `account_number` to `SubmitOrderRequest` to enable the subscription opt-in UI on the Pesapal iframe. Optionally pre-fill subscription details with `subscription_details` object:

```json
{
  "account_number": "CUST-001",
  "subscription_details": {
    "start_date": "24-01-2024",
    "end_date": "31-12-2024",
    "frequency": "MONTHLY"
  }
}
```

Frequency values: `DAILY`, `WEEKLY`, `MONTHLY`, `YEARLY`

Recurring IPN calls have `OrderNotificationType=RECURRING`. Respond with:
```json
{"orderNotificationType":"RECURRING","orderTrackingId":"...","orderMerchantReference":"555-678","status":200}
```

---

## Language-Specific Modules

Read the appropriate reference file for the full module template:

- **JavaScript** → `references/javascript.md`
- **Python** → `references/python.md`
- **PHP** → `references/php.md`

If the user asks for multiple languages, generate all relevant modules.

---

## Common Pitfalls to Warn About

- **Never skip IPN registration** — `notification_id` is required in every order
- **Always call GetTransactionStatus** from callback and IPN — the callback/IPN params do NOT include payment status
- **Token refresh** — tokens expire in 5 min; always auto-refresh
- **Callback page must NOT return JSON** — instead, redirect the customer to a results page
- **IPN endpoint MUST return JSON** — with `status: 200` or `status: 500`
- **Store `order_tracking_id`** — needed for status checks, cancellations
- **Store `confirmation_code`** — needed for refunds (from GetTransactionStatus response)
- **Unique order IDs** — never reuse `id` across orders
- **Iframe vs redirect** — iframe keeps the customer on your site; redirect sends them to Pesapal