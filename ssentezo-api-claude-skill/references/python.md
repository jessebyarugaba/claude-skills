# Ssentezo API — Python Integration Module

Generate this complete Python module. Requires: `pip install requests`.

```python
# ssentezo.py
# Complete Ssentezo Wallet API integration module
# Requirements: pip install requests

import base64
import time
import uuid
import requests
from dataclasses import dataclass
from typing import Optional


class SsentezoError(Exception):
    """Raised when the Ssentezo API returns an error."""
    def __init__(self, code: str, message: str, status_code: int = None):
        super().__init__(message)
        self.code = code
        self.status_code = status_code


class SsentezoClient:
    """
    Complete client for the Ssentezo Wallet API.

    Args:
        api_user: Your Ssentezo API username
        api_key:  Your Ssentezo API key
        sandbox:  Use sandbox environment (default: False)
    """

    LIVE_URL = 'https://wallet.ssentezo.com/api'
    SANDBOX_URL = 'https://devwallet.ssentezo.com/api'

    def __init__(self, api_user: str, api_key: str, sandbox: bool = False):
        self.base_url = self.SANDBOX_URL if sandbox else self.LIVE_URL
        credentials = f"{api_user}:{api_key}"
        encoded = base64.b64encode(credentials.encode()).decode()
        self.headers = {
            'Authorization': f'Basic {encoded}',
            'Content-Type': 'application/json',
        }

    # ── Internal request helper ────────────────────────────────────────────

    def _request(self, endpoint: str, body: dict = None, retries: int = 3) -> dict:
        url = f"{self.base_url}{endpoint}"
        for attempt in range(retries + 1):
            try:
                response = requests.post(url, headers=self.headers, json=body, timeout=30)
            except requests.exceptions.RequestException as e:
                raise SsentezoError('NETWORK_ERROR', str(e))

            if response.status_code == 429:
                if attempt == retries:
                    raise SsentezoError('RATE_LIMIT_EXCEEDED', 'Rate limit exceeded after retries', 429)
                time.sleep(2 ** attempt)
                continue

            data = response.json()
            if data.get('response') == 'ERROR':
                error = data.get('error', {})
                raise SsentezoError(
                    error.get('code', 'API_ERROR'),
                    error.get('message', str(error)),
                    response.status_code,
                )

            return data.get('data', {})

    # ── API Methods ────────────────────────────────────────────────────────

    def check_balance(self) -> dict:
        """
        Get current wallet balance.

        Returns:
            dict with keys: amount (int), formatted (str), currency (str)
        """
        return self._request('/acc_balance', {'currency': 'UGX'})

    def verify_phone(self, msisdn: str) -> dict:
        """
        Verify the name registered to a phone number.

        Args:
            msisdn: International format, e.g. "256770691484"

        Returns:
            dict with keys: msisdn, FirstName, Surname
        """
        return self._request('/msisdn-verification', {'msisdn': msisdn})

    def collect_money(
        self,
        msisdn: str,
        amount: int,
        reason: str,
        name: Optional[str] = None,
        success_callback: Optional[str] = None,
        failure_callback: Optional[str] = None,
        external_ref: Optional[str] = None,
    ) -> dict:
        """
        Collect money FROM a mobile money account INTO your wallet (deposit).

        Args:
            msisdn:           Payer's phone in international format
            amount:           Amount in UGX (500–7,000,000)
            reason:           Description of collection
            name:             Payer's name (optional)
            success_callback: URL to call on success (optional)
            failure_callback: URL to call on failure (optional)
            external_ref:     Unique reference (auto-generated if not provided)

        Returns:
            dict with keys: transactionStatus, ssentezoWalletReference, financialTransactionId
        """
        body = {
            'externalReference': external_ref or str(uuid.uuid4()),
            'msisdn': msisdn,
            'amount': amount,
            'currency': 'UGX',
            'reason': reason,
        }
        if name:
            body['name'] = name
        if success_callback:
            body['success_callback'] = success_callback
        if failure_callback:
            body['failure_callback'] = failure_callback

        return self._request('/deposit', body)

    def send_money(
        self,
        msisdn: str,
        amount: int,
        reason: str,
        name: Optional[str] = None,
        success_callback: Optional[str] = None,
        failure_callback: Optional[str] = None,
        external_ref: Optional[str] = None,
    ) -> dict:
        """
        Send money FROM your wallet TO a mobile money account (withdraw).

        Args:
            msisdn:           Recipient's phone in international format
            amount:           Amount in UGX (500–7,000,000)
            reason:           Description of payment
            name:             Recipient's name (optional)
            success_callback: URL to call on success (optional)
            failure_callback: URL to call on failure (optional)
            external_ref:     Unique reference (auto-generated if not provided)

        Returns:
            dict with keys: transactionStatus, ssentezoWalletReference, financialTransactionId
        """
        body = {
            'externalReference': external_ref or str(uuid.uuid4()),
            'msisdn': msisdn,
            'amount': amount,
            'currency': 'UGX',
            'reason': reason,
        }
        if name:
            body['name'] = name
        if success_callback:
            body['success_callback'] = success_callback
        if failure_callback:
            body['failure_callback'] = failure_callback

        return self._request('/withdraw', body)

    def get_transaction_status(self, external_reference: str) -> dict:
        """
        Check the status of a mobile money transaction.

        Args:
            external_reference: The ref used when creating the transaction
        """
        return self._request(f'/get_status/{external_reference}')

    def poll_transaction_status(
        self,
        external_reference: str,
        interval_seconds: float = 8.0,
        max_attempts: int = 12,
    ) -> dict:
        """
        Poll transaction status until it resolves or times out.

        Args:
            external_reference: Transaction reference
            interval_seconds:   Seconds between polls (default: 8)
            max_attempts:       Maximum number of polls (default: 12)
        """
        for attempt in range(max_attempts):
            result = self.get_transaction_status(external_reference)
            if result.get('transactionStatus') != 'PENDING':
                return result
            if attempt < max_attempts - 1:
                time.sleep(interval_seconds)

        raise SsentezoError(
            'POLL_TIMEOUT',
            f'Transaction still PENDING after {max_attempts} attempts',
        )

    def get_banks(self) -> list:
        """
        Get list of supported banks for bank transfers.

        Returns:
            list of dicts with keys: id, bank_name, address, swift_code
        """
        data = self._request('/push-to-bank/get-banks')
        return data.get('banks', [])

    def bank_transfer(
        self,
        bank_id: int,
        account_name: str,
        account_number: str,
        amount: int,
        reason: str,
        external_ref: Optional[str] = None,
    ) -> dict:
        """
        Transfer money from your wallet to a bank account.

        Args:
            bank_id:        Bank ID from get_banks()
            account_name:   Account holder name
            account_number: Bank account number
            amount:         Amount in UGX (minimum 50,000)
            reason:         Transaction narration
            external_ref:   Unique reference (auto-generated if not provided)
        """
        return self._request('/push-to-bank/request-bank-transfer', {
            'external_reference': external_ref or str(uuid.uuid4()),
            'bank_id': bank_id,
            'account_name': account_name,
            'account_number': account_number,
            'amount': str(amount),
            'reason': reason,
        })

    def get_bank_transfer_status(self, external_reference: str) -> dict:
        """
        Check the status of a bank transfer.

        Args:
            external_reference: The ref used when creating the bank transfer
        """
        return self._request('/push-to-bank/check-bank-transfer-status', {
            'external_reference': external_reference,
        })
```

## Usage Example

```python
from ssentezo import SsentezoClient, SsentezoError

client = SsentezoClient('your_api_user', 'your_api_key', sandbox=True)

try:
    # Check balance
    balance = client.check_balance()
    print(f"Balance: UGX {balance['formatted']}")

    # Verify phone before transacting
    holder = client.verify_phone('256770691484')
    print(f"Phone registered to: {holder['FirstName']} {holder['Surname']}")

    # Collect money
    collection = client.collect_money(
        msisdn='256770691484',
        amount=5000,
        reason='Payment for Order #1042',
        success_callback='https://yourapp.com/callbacks/success',
        failure_callback='https://yourapp.com/callbacks/failure',
    )
    print(f"Collection initiated: {collection['ssentezoWalletReference']}")

    # Poll status (if not using callbacks)
    final = client.poll_transaction_status(collection['externalReference'])
    print(f"Final status: {final['transactionStatus']}")

    # Bank transfer
    banks = client.get_banks()
    stanbic = next(b for b in banks if b['bank_name'] == 'Stanbic Bank')
    transfer = client.bank_transfer(
        bank_id=stanbic['id'],
        account_name='Jane Doe',
        account_number='9030012345678',
        amount=50000,
        reason='Salary payment',
    )
    print(f"Bank transfer initiated: {transfer['ssentezoWalletReference']}")

except SsentezoError as e:
    print(f"Ssentezo error [{e.code}]: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
```

## Callback Endpoint Example (Flask)

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/callbacks/success', methods=['POST'])
def handle_success_callback():
    data = request.json.get('data', {})
    external_ref = data.get('externalReference')
    status = data.get('transactionStatus')

    # Respond quickly (within 5 seconds)
    # Update your database asynchronously if needed
    print(f"Transaction {external_ref} → {status}")
    # update_order_status(external_ref, status)

    return '', 200

if __name__ == '__main__':
    app.run(port=5000)
```

## Django REST Framework Callback Example

```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework.permissions import AllowAny

class SsentezoCallbackView(APIView):
    permission_classes = [AllowAny]  # Ssentezo cannot send auth headers

    def post(self, request):
        data = request.data.get('data', {})
        external_ref = data.get('externalReference')
        status = data.get('transactionStatus')

        # Update order/transaction in DB
        # Order.objects.filter(ref=external_ref).update(status=status)

        return Response(status=200)
```