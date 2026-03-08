# Ssentezo API — JavaScript Integration Module

Generate this complete ES module (works in Node.js and modern browsers).

```javascript
// ssentezo.js
// Complete Ssentezo Wallet API integration module
// Install dependency: npm install uuid

import { v4 as uuidv4 } from 'uuid';

class SsentezoClient {
  /**
   * @param {string} apiUser  - Your Ssentezo API username
   * @param {string} apiKey   - Your Ssentezo API key
   * @param {boolean} sandbox - Use sandbox environment (default: false)
   */
  constructor(apiUser, apiKey, sandbox = false) {
    this.baseUrl = sandbox
      ? 'https://devwallet.ssentezo.com/api'
      : 'https://wallet.ssentezo.com/api';
    this.authHeader = 'Basic ' + btoa(`${apiUser}:${apiKey}`);
  }

  // ─── Internal request helper ───────────────────────────────────────────────

  async #request(endpoint, body = null, retries = 3) {
    const url = `${this.baseUrl}${endpoint}`;
    const options = {
      method: 'POST',
      headers: {
        'Authorization': this.authHeader,
        'Content-Type': 'application/json',
      },
    };
    if (body) options.body = JSON.stringify(body);

    for (let attempt = 0; attempt <= retries; attempt++) {
      const response = await fetch(url, options);

      if (response.status === 429) {
        if (attempt === retries) throw new SsentezoError('RATE_LIMIT_EXCEEDED', 'Rate limit exceeded after retries', 429);
        const delay = Math.pow(2, attempt) * 1000;
        await new Promise(r => setTimeout(r, delay));
        continue;
      }

      const data = await response.json();

      if (data.response === 'ERROR') {
        throw new SsentezoError(
          data.error?.code || 'API_ERROR',
          data.error?.message || JSON.stringify(data.error),
          response.status
        );
      }

      return data.data;
    }
  }

  // ─── API Methods ───────────────────────────────────────────────────────────

  /**
   * Check your wallet balance.
   * @returns {{ amount: number, formatted: string, currency: string }}
   */
  async checkBalance() {
    return this.#request('/acc_balance', { currency: 'UGX' });
  }

  /**
   * Verify the name registered to a phone number before transacting.
   * @param {string} msisdn - International format, e.g. "256770691484"
   * @returns {{ msisdn: string, FirstName: string, Surname: string }}
   */
  async verifyPhone(msisdn) {
    return this.#request('/msisdn-verification', { msisdn });
  }

  /**
   * Collect money FROM a mobile money account INTO your wallet.
   * @param {object} params
   * @param {string} params.msisdn           - Payer's phone (international format)
   * @param {number} params.amount           - Amount in UGX (500–7,000,000)
   * @param {string} params.reason           - Description of collection
   * @param {string} [params.name]           - Payer's name (optional)
   * @param {string} [params.successCallback] - URL to call on success
   * @param {string} [params.failureCallback] - URL to call on failure
   * @param {string} [params.externalRef]    - Unique ref (auto-generated if omitted)
   * @returns {{ transactionStatus, ssentezoWalletReference, financialTransactionId }}
   */
  async collectMoney({ msisdn, amount, reason, name, successCallback, failureCallback, externalRef }) {
    const body = {
      externalReference: externalRef || uuidv4(),
      msisdn,
      amount,
      currency: 'UGX',
      reason,
      ...(name && { name }),
      ...(successCallback && { success_callback: successCallback }),
      ...(failureCallback && { failure_callback: failureCallback }),
    };
    return this.#request('/deposit', body);
  }

  /**
   * Send money FROM your wallet TO a mobile money account.
   * @param {object} params
   * @param {string} params.msisdn           - Recipient's phone (international format)
   * @param {number} params.amount           - Amount in UGX (500–7,000,000)
   * @param {string} params.reason           - Description of payment
   * @param {string} [params.name]           - Recipient's name (optional)
   * @param {string} [params.successCallback] - URL to call on success
   * @param {string} [params.failureCallback] - URL to call on failure
   * @param {string} [params.externalRef]    - Unique ref (auto-generated if omitted)
   * @returns {{ transactionStatus, ssentezoWalletReference, financialTransactionId }}
   */
  async sendMoney({ msisdn, amount, reason, name, successCallback, failureCallback, externalRef }) {
    const body = {
      externalReference: externalRef || uuidv4(),
      msisdn,
      amount,
      currency: 'UGX',
      reason,
      ...(name && { name }),
      ...(successCallback && { success_callback: successCallback }),
      ...(failureCallback && { failure_callback: failureCallback }),
    };
    return this.#request('/withdraw', body);
  }

  /**
   * Check status of a mobile money transaction.
   * @param {string} externalReference - The ref used when creating the transaction
   */
  async getTransactionStatus(externalReference) {
    return this.#request(`/get_status/${externalReference}`);
  }

  /**
   * Poll transaction status until it resolves (or times out).
   * @param {string} externalReference
   * @param {object} [options]
   * @param {number} [options.intervalMs=8000]  - Polling interval in ms
   * @param {number} [options.maxAttempts=12]   - Max number of polls
   */
  async pollTransactionStatus(externalReference, { intervalMs = 8000, maxAttempts = 12 } = {}) {
    for (let i = 0; i < maxAttempts; i++) {
      const result = await this.getTransactionStatus(externalReference);
      if (result.transactionStatus !== 'PENDING') return result;
      if (i < maxAttempts - 1) await new Promise(r => setTimeout(r, intervalMs));
    }
    throw new SsentezoError('POLL_TIMEOUT', `Transaction still PENDING after ${maxAttempts} attempts`);
  }

  /**
   * Get list of supported banks for bank transfers.
   * @returns {Array<{ id: number, bank_name: string, address: string, swift_code: string }>}
   */
  async getBanks() {
    const data = await this.#request('/push-to-bank/get-banks');
    return data.banks;
  }

  /**
   * Transfer money from your wallet to a bank account.
   * @param {object} params
   * @param {number} params.bankId         - Bank ID from getBanks()
   * @param {string} params.accountName    - Account holder name
   * @param {string} params.accountNumber  - Bank account number
   * @param {number} params.amount         - Amount in UGX (minimum 50,000)
   * @param {string} params.reason         - Transaction narration
   * @param {string} [params.externalRef]  - Unique ref (auto-generated if omitted)
   */
  async bankTransfer({ bankId, accountName, accountNumber, amount, reason, externalRef }) {
    return this.#request('/push-to-bank/request-bank-transfer', {
      external_reference: externalRef || uuidv4(),
      bank_id: bankId,
      account_name: accountName,
      account_number: accountNumber,
      amount: String(amount),
      reason,
    });
  }

  /**
   * Check the status of a bank transfer.
   * @param {string} externalReference
   */
  async getBankTransferStatus(externalReference) {
    return this.#request('/push-to-bank/check-bank-transfer-status', {
      external_reference: externalReference,
    });
  }
}

// ─── Custom Error Class ────────────────────────────────────────────────────

class SsentezoError extends Error {
  constructor(code, message, statusCode) {
    super(message);
    this.name = 'SsentezoError';
    this.code = code;
    this.statusCode = statusCode;
  }
}

export { SsentezoClient, SsentezoError };
```

## Usage Example

```javascript
import { SsentezoClient, SsentezoError } from './ssentezo.js';

const client = new SsentezoClient('your_api_user', 'your_api_key', true); // true = sandbox

async function main() {
  try {
    // Check balance
    const balance = await client.checkBalance();
    console.log(`Balance: UGX ${balance.formatted}`);

    // Verify phone before transacting
    const holder = await client.verifyPhone('256770691484');
    console.log(`Phone registered to: ${holder.FirstName} ${holder.Surname}`);

    // Collect money (deposit)
    const collection = await client.collectMoney({
      msisdn: '256770691484',
      amount: 5000,
      reason: 'Payment for Order #1042',
      successCallback: 'https://yourapp.com/callbacks/success',
      failureCallback: 'https://yourapp.com/callbacks/failure',
    });
    console.log('Collection initiated:', collection.ssentezoWalletReference);

    // Poll until complete (if not using callbacks)
    const final = await client.pollTransactionStatus(collection.externalReference);
    console.log('Final status:', final.transactionStatus);

    // Bank transfer
    const banks = await client.getBanks();
    const stanbic = banks.find(b => b.bank_name === 'Stanbic Bank');
    const transfer = await client.bankTransfer({
      bankId: stanbic.id,
      accountName: 'Jane Doe',
      accountNumber: '9030012345678',
      amount: 50000,
      reason: 'Salary payment',
    });
    console.log('Bank transfer initiated:', transfer.ssentezoWalletReference);

  } catch (err) {
    if (err instanceof SsentezoError) {
      console.error(`Ssentezo error [${err.code}]: ${err.message}`);
    } else {
      console.error('Unexpected error:', err);
    }
  }
}

main();
```

## Callback Endpoint Example (Express.js)

```javascript
import express from 'express';
const app = express();
app.use(express.json());

app.post('/callbacks/success', (req, res) => {
  const { data } = req.body;
  const { transactionStatus, externalReference, ssentezoWalletReference } = data;

  // Always respond quickly (within 5 seconds)
  res.sendStatus(200);

  // Update your database
  console.log(`Transaction ${externalReference} → ${transactionStatus}`);
  // updateOrderStatus(externalReference, transactionStatus);
});

app.listen(3000);
```