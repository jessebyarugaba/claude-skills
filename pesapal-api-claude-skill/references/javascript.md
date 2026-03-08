# Pesapal API 3.0 — JavaScript Integration Module

Complete ES module (Node.js). Install: `npm install node-fetch` (or use built-in fetch in Node 18+)

```javascript
// pesapal.js
// Complete Pesapal API 3.0 integration module
// Node 18+: uses built-in fetch. Earlier: npm install node-fetch

class PesapalError extends Error {
  constructor(message, code = null, errorType = null) {
    super(message);
    this.name = 'PesapalError';
    this.code = code;
    this.errorType = errorType;
  }
}

class PesapalClient {
  /**
   * @param {string}  consumerKey    Your Pesapal consumer key
   * @param {string}  consumerSecret Your Pesapal consumer secret
   * @param {boolean} sandbox        Use sandbox environment (default: false)
   */
  constructor(consumerKey, consumerSecret, sandbox = false) {
    this.baseUrl        = sandbox
      ? 'https://cybqa.pesapal.com/pesapalv3'
      : 'https://pay.pesapal.com/v3';
    this.consumerKey    = consumerKey;
    this.consumerSecret = consumerSecret;
    this._token         = null;
    this._tokenExpiry   = null; // Date
  }

  // ── Token Management ───────────────────────────────────────────────────────

  async #getToken() {
    const now = new Date();
    // Refresh if expired or within 60 seconds of expiry
    if (!this._token || !this._tokenExpiry || (this._tokenExpiry - now) < 60_000) {
      await this.#refreshToken();
    }
    return this._token;
  }

  async #refreshToken() {
    const url = `${this.baseUrl}/api/Auth/RequestToken`;
    let data;
    try {
      const res = await fetch(url, {
        method: 'POST',
        headers: { 'Accept': 'application/json', 'Content-Type': 'application/json' },
        body: JSON.stringify({ consumer_key: this.consumerKey, consumer_secret: this.consumerSecret }),
      });
      data = await res.json();
    } catch (e) {
      throw new PesapalError(`Network error during authentication: ${e.message}`);
    }

    if (data.error) {
      throw new PesapalError(data.error.message, data.error.code, data.error.type);
    }

    this._token       = data.token;
    this._tokenExpiry = new Date(data.expiryDate);
  }

  async #headers() {
    return {
      'Authorization': `Bearer ${await this.#getToken()}`,
      'Accept':        'application/json',
      'Content-Type':  'application/json',
    };
  }

  // ── Internal request helpers ───────────────────────────────────────────────

  async #post(endpoint, body) {
    const url = `${this.baseUrl}${endpoint}`;
    let data;
    try {
      const res = await fetch(url, {
        method: 'POST',
        headers: await this.#headers(),
        body: JSON.stringify(body),
      });
      data = await res.json();
    } catch (e) {
      throw new PesapalError(`Network error: ${e.message}`);
    }
    if (data?.error) throw new PesapalError(data.error.message, data.error.code, data.error.type);
    return data;
  }

  async #get(endpoint, params = {}) {
    const query = new URLSearchParams(params).toString();
    const url   = `${this.baseUrl}${endpoint}${query ? '?' + query : ''}`;
    let data;
    try {
      const res = await fetch(url, { method: 'GET', headers: await this.#headers() });
      data = await res.json();
    } catch (e) {
      throw new PesapalError(`Network error: ${e.message}`);
    }
    if (data?.error) throw new PesapalError(data.error.message, data.error.code, data.error.type);
    return data;
  }

  // ── IPN Management ─────────────────────────────────────────────────────────

  /**
   * Register an IPN (Instant Payment Notification) URL.
   * Do this ONCE and store the returned ipn_id as your notification_id.
   *
   * @param {string} url              Your publicly accessible IPN endpoint
   * @param {string} notificationType HTTP method: 'GET' or 'POST' (default: 'GET')
   * @returns {{ url, created_date, ipn_id, ipn_status, ipn_status_description }}
   */
  async registerIPN(url, notificationType = 'GET') {
    return this.#post('/api/URLSetup/RegisterIPN', {
      url,
      ipn_notification_type: notificationType.toUpperCase(),
    });
  }

  /**
   * Get all registered IPN URLs for your account.
   * @returns {Array<{ url, created_date, ipn_id, status }>}
   */
  async getIPNList() {
    return this.#get('/api/URLSetup/GetIpnList');
  }

  // ── Order / Payment ────────────────────────────────────────────────────────

  /**
   * Create a payment order and get a redirect URL for the customer.
   *
   * @param {object} params
   * @param {number} params.amount              Amount to charge
   * @param {string} params.currency            ISO currency code e.g. 'UGX', 'KES'
   * @param {string} params.description         Order description (max 100 chars)
   * @param {string} params.notificationId      IPN ID from registerIPN() — required
   * @param {string} params.callbackUrl         URL Pesapal redirects customer to after payment
   * @param {object} params.billingAddress      Customer details (see below)
   * @param {string} [params.orderId]           Your unique order ref (auto-generated if omitted)
   * @param {string} [params.cancellationUrl]   URL shown if customer cancels
   * @param {string} [params.branch]            Branch/store name
   * @param {string} [params.redirectMode]      'TOP_WINDOW' or 'PARENT_WINDOW'
   * @param {string} [params.accountNumber]     Enables recurring payment opt-in
   * @param {object} [params.subscriptionDetails] Pre-filled recurring details
   *
   * billingAddress: { email_address, phone_number, country_code, first_name,
   *                   middle_name, last_name, line_1, line_2, city, state, postal_code, zip_code }
   * subscriptionDetails: { start_date: 'dd-MM-yyyy', end_date: 'dd-MM-yyyy',
   *                        frequency: 'DAILY'|'WEEKLY'|'MONTHLY'|'YEARLY' }
   *
   * @returns {{ order_tracking_id, merchant_reference, redirect_url, status }}
   */
  async submitOrder({
    amount, currency, description, notificationId, callbackUrl, billingAddress,
    orderId, cancellationUrl, branch, redirectMode, accountNumber, subscriptionDetails,
  }) {
    const body = {
      id:              orderId || crypto.randomUUID(),
      currency,
      amount,
      description:     description.substring(0, 100),
      callback_url:    callbackUrl,
      notification_id: notificationId,
      billing_address: billingAddress,
    };
    if (cancellationUrl)    body.cancellation_url     = cancellationUrl;
    if (branch)             body.branch               = branch;
    if (redirectMode)       body.redirect_mode        = redirectMode;
    if (accountNumber)      body.account_number       = accountNumber;
    if (subscriptionDetails) body.subscription_details = subscriptionDetails;

    return this.#post('/api/Transactions/SubmitOrderRequest', body);
  }

  /**
   * Get the payment status of an order.
   * Always call this from your callback and IPN handlers —
   * Pesapal does NOT include payment status in callback/IPN params.
   *
   * @param {string} orderTrackingId Pesapal's order tracking ID
   * @returns {{ payment_method, amount, payment_status_description, status_code,
   *             confirmation_code, merchant_reference, currency, ... }}
   *
   * status_code: 0=INVALID, 1=COMPLETED, 2=FAILED, 3=REVERSED
   */
  async getTransactionStatus(orderTrackingId) {
    return this.#get('/api/Transactions/GetTransactionStatus', { orderTrackingId });
  }

  // ── Refund ─────────────────────────────────────────────────────────────────

  /**
   * Request a refund for a completed payment.
   *
   * @param {string} confirmationCode From getTransactionStatus() response
   * @param {number} amount           Amount to refund
   * @param {string} username         Name of person initiating the refund
   * @param {string} remarks          Reason for the refund
   * @returns {{ status, message }}
   */
  async requestRefund(confirmationCode, amount, username, remarks) {
    return this.#post('/api/Transactions/RefundRequest', {
      confirmation_code: confirmationCode,
      amount:            String(amount),
      username,
      remarks,
    });
  }

  // ── Cancellation ───────────────────────────────────────────────────────────

  /**
   * Cancel a pending or failed order.
   * Cannot cancel COMPLETED payments — use requestRefund() instead.
   *
   * @param {string} orderTrackingId Pesapal's order tracking ID
   * @returns {{ status, message }}
   */
  async cancelOrder(orderTrackingId) {
    return this.#post('/api/Transactions/CancelOrder', { order_tracking_id: orderTrackingId });
  }

  // ── IPN Response Builder ───────────────────────────────────────────────────

  /**
   * Build the JSON response your IPN endpoint must return to Pesapal.
   *
   * @param {string} orderTrackingId
   * @param {string} merchantReference
   * @param {string} notificationType  'IPNCHANGE' or 'RECURRING'
   * @param {number} status            200 = OK, 500 = error
   */
  static buildIPNResponse(orderTrackingId, merchantReference, notificationType = 'IPNCHANGE', status = 200) {
    return {
      orderNotificationType:  notificationType,
      orderTrackingId,
      orderMerchantReference: merchantReference,
      status,
    };
  }
}

export { PesapalClient, PesapalError };
```

---

## Usage Example

```javascript
import { PesapalClient, PesapalError } from './pesapal.js';

const client = new PesapalClient('your_consumer_key', 'your_consumer_secret', true); // sandbox

try {
  // Step 1: Register IPN (do once, store ipn_id)
  const ipn = await client.registerIPN('https://yourapp.com/ipn/pesapal', 'POST');
  const notificationId = ipn.ipn_id;
  console.log('IPN ID:', notificationId);

  // Step 2: Submit order
  const order = await client.submitOrder({
    amount: 50000,
    currency: 'UGX',
    description: 'Order #1042 — Premium Plan',
    notificationId,
    callbackUrl: 'https://yourapp.com/payments/callback',
    cancellationUrl: 'https://yourapp.com/payments/cancelled',
    billingAddress: {
      email_address: 'john@example.com',
      phone_number:  '256770691484',
      country_code:  'UG',
      first_name:    'John',
      last_name:     'Doe',
    },
  });
  console.log('Redirect URL:', order.redirect_url);
  // Store order.order_tracking_id in your DB

  // Step 3: Check transaction status (call from callback & IPN)
  const status = await client.getTransactionStatus(order.order_tracking_id);
  console.log('Status:', status.payment_status_description); // COMPLETED, FAILED, etc.
  console.log('Confirmation code:', status.confirmation_code); // Store this for refunds

  // Refund
  if (status.status_code === 1) { // COMPLETED
    const refund = await client.requestRefund(
      status.confirmation_code,
      50000,
      'Admin',
      'Customer requested cancellation'
    );
    console.log('Refund:', refund.message);
  }

} catch (err) {
  if (err instanceof PesapalError) {
    console.error(`Pesapal error [${err.code}]: ${err.message}`);
  } else {
    console.error('Unexpected error:', err);
  }
}
```

---

## IPN + Callback Handler — Express.js

```javascript
import express from 'express';
import { PesapalClient } from './pesapal.js';

const app    = express();
const client = new PesapalClient('your_key', 'your_secret');

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// IPN handler — handles GET and POST from Pesapal
app.all('/ipn/pesapal', async (req, res) => {
  const params = req.method === 'GET' ? req.query : req.body;

  const trackingId  = params.OrderTrackingId;
  const merchantRef = params.OrderMerchantReference;
  const notifType   = params.OrderNotificationType || 'IPNCHANGE';

  try {
    const status = await client.getTransactionStatus(trackingId);
    // Update your DB: order status, confirmation code, etc.
    // await db.orders.update({ trackingId }, { status: status.payment_status_description });

    res.json(PesapalClient.buildIPNResponse(trackingId, merchantRef, notifType, 200));
  } catch (err) {
    console.error('IPN error:', err);
    res.json(PesapalClient.buildIPNResponse(trackingId, merchantRef, notifType, 500));
  }
});

// Callback handler — redirect customer, do NOT return JSON
app.get('/payments/callback', async (req, res) => {
  const { OrderTrackingId, OrderMerchantReference } = req.query;

  const status = await client.getTransactionStatus(OrderTrackingId);

  if (status.status_code === 1) {
    return res.redirect(`/orders/${OrderMerchantReference}/success`);
  } else {
    return res.redirect(`/orders/${OrderMerchantReference}/failed`);
  }
});

app.listen(3000);
```