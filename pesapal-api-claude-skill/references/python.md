# Pesapal API 3.0 — Python Integration Module

Complete Python integration. Requirements: `pip install requests`

```python
# pesapal.py
# Complete Pesapal API 3.0 integration module
# Requirements: pip install requests

import uuid
import time
import requests
from datetime import datetime, timezone
from typing import Optional


class PesapalError(Exception):
    """Raised when Pesapal returns an error response."""
    def __init__(self, message: str, code: str = None, error_type: str = None):
        super().__init__(message)
        self.code = code
        self.error_type = error_type


class PesapalClient:
    """
    Complete client for the Pesapal API 3.0.

    Handles automatic token refresh (tokens expire every 5 minutes).

    Args:
        consumer_key:    Your Pesapal consumer key
        consumer_secret: Your Pesapal consumer secret
        sandbox:         Use sandbox environment (default: False)

    Example:
        client = PesapalClient('your_key', 'your_secret', sandbox=True)
    """

    LIVE_URL    = 'https://pay.pesapal.com/v3'
    SANDBOX_URL = 'https://cybqa.pesapal.com/pesapalv3'

    def __init__(self, consumer_key: str, consumer_secret: str, sandbox: bool = False):
        self.base_url        = self.SANDBOX_URL if sandbox else self.LIVE_URL
        self.consumer_key    = consumer_key
        self.consumer_secret = consumer_secret
        self._token          = None
        self._token_expiry   = None  # datetime

    # ── Token Management (auto-refresh) ───────────────────────────────────────

    def _get_token(self) -> str:
        """Return a valid token, refreshing if expired or missing."""
        now = datetime.now(timezone.utc)
        # Refresh if no token or within 60 seconds of expiry (4-min buffer)
        if self._token is None or self._token_expiry is None or (self._token_expiry - now).total_seconds() < 60:
            self._refresh_token()
        return self._token

    def _refresh_token(self):
        """Fetch a fresh Bearer token from Pesapal."""
        url = f"{self.base_url}/api/Auth/RequestToken"
        try:
            response = requests.post(
                url,
                json={'consumer_key': self.consumer_key, 'consumer_secret': self.consumer_secret},
                headers={'Accept': 'application/json', 'Content-Type': 'application/json'},
                timeout=30,
            )
            data = response.json()
        except requests.exceptions.RequestException as e:
            raise PesapalError(f"Network error during authentication: {e}")

        if data.get('error'):
            err = data['error']
            raise PesapalError(err.get('message', 'Auth failed'), err.get('code'), err.get('type'))

        self._token = data['token']
        # expiryDate is UTC, e.g. "2021-08-26T12:29:30.5177702Z"
        expiry_str = data.get('expiryDate', '')
        try:
            # Truncate microseconds beyond 6 digits if present
            expiry_str = expiry_str[:26] + 'Z' if len(expiry_str) > 27 else expiry_str
            self._token_expiry = datetime.fromisoformat(expiry_str.replace('Z', '+00:00'))
        except Exception:
            # Fallback: assume 5 minutes from now
            self._token_expiry = datetime.now(timezone.utc).replace(microsecond=0)
            self._token_expiry = self._token_expiry.replace(
                minute=self._token_expiry.minute + 4
            )

    def _headers(self) -> dict:
        return {
            'Authorization': f'Bearer {self._get_token()}',
            'Accept': 'application/json',
            'Content-Type': 'application/json',
        }

    # ── Internal request helpers ───────────────────────────────────────────────

    def _post(self, endpoint: str, body: dict) -> dict:
        url = f"{self.base_url}{endpoint}"
        try:
            response = requests.post(url, json=body, headers=self._headers(), timeout=30)
            data = response.json()
        except requests.exceptions.RequestException as e:
            raise PesapalError(f"Network error: {e}")

        if isinstance(data, dict) and data.get('error'):
            err = data['error']
            raise PesapalError(err.get('message', 'API error'), err.get('code'), err.get('type'))
        return data

    def _get(self, endpoint: str, params: dict = None) -> dict:
        url = f"{self.base_url}{endpoint}"
        try:
            response = requests.get(url, params=params, headers=self._headers(), timeout=30)
            data = response.json()
        except requests.exceptions.RequestException as e:
            raise PesapalError(f"Network error: {e}")

        if isinstance(data, dict) and data.get('error'):
            err = data['error']
            raise PesapalError(err.get('message', 'API error'), err.get('code'), err.get('type'))
        return data

    # ── IPN Management ────────────────────────────────────────────────────────

    def register_ipn(self, url: str, notification_type: str = 'GET') -> dict:
        """
        Register an IPN (Instant Payment Notification) URL.

        Do this ONCE and store the returned ipn_id. You need the ipn_id
        as notification_id when submitting every order.

        Args:
            url:               Your publicly accessible IPN endpoint
            notification_type: HTTP method Pesapal will use — 'GET' or 'POST'

        Returns:
            dict with keys: url, created_date, ipn_id, ipn_status, ipn_status_description

        Important:
            - IPN URL must be publicly accessible (no localhost)
            - Do NOT require authentication on this endpoint
            - Whitelist pesapal.com domain if you have firewall rules
        """
        return self._post('/api/URLSetup/RegisterIPN', {
            'url': url,
            'ipn_notification_type': notification_type.upper(),
        })

    def get_ipn_list(self) -> list:
        """
        Get all registered IPN URLs for your account.

        Returns:
            list of dicts: [{ url, created_date, ipn_id, status }, ...]
        """
        return self._get('/api/URLSetup/GetIpnList')

    # ── Order / Payment ───────────────────────────────────────────────────────

    def submit_order(
        self,
        amount: float,
        currency: str,
        description: str,
        notification_id: str,
        callback_url: str,
        billing_address: dict,
        order_id: Optional[str] = None,
        cancellation_url: Optional[str] = None,
        branch: Optional[str] = None,
        redirect_mode: Optional[str] = None,
        account_number: Optional[str] = None,
        subscription_details: Optional[dict] = None,
    ) -> dict:
        """
        Create a payment order and get a redirect URL for the customer.

        Args:
            amount:               Amount to charge (float)
            currency:             ISO currency code e.g. 'UGX', 'KES', 'USD'
            description:          Order description (max 100 chars)
            notification_id:      IPN ID from register_ipn() — required
            callback_url:         URL Pesapal redirects customer to after payment
            billing_address:      Customer details dict (see below)
            order_id:             Your unique order ref (max 50 chars, auto-generated if None)
                                  Allowed: alphanumeric, - _ . :  NOT: spaces @ # $ % & / \ ? =
            cancellation_url:     URL shown if customer clicks cancel (optional)
            branch:               Branch/store name for multi-location businesses (optional)
            redirect_mode:        'TOP_WINDOW' or 'PARENT_WINDOW' (optional, default TOP_WINDOW)
            account_number:       Customer account/invoice number — enables recurring payment opt-in
            subscription_details: Dict with start_date, end_date, frequency for pre-filled recurring

        billing_address dict:
            {
                'email_address': 'john@example.com',   # Required if no phone_number
                'phone_number': '0723000000',           # Required if no email_address
                'country_code': 'UG',                  # 2-char ISO 3166-1
                'first_name': 'John',
                'middle_name': '',
                'last_name': 'Doe',
                'line_1': 'Kampala Road',
                'city': 'Kampala',
                'state': '',                           # Max 3 chars
                'postal_code': '',
                'zip_code': '',
            }

        subscription_details dict (optional, for recurring payments):
            {
                'start_date': '24-01-2024',   # dd-MM-yyyy
                'end_date':   '31-12-2024',   # dd-MM-yyyy
                'frequency':  'MONTHLY',       # DAILY, WEEKLY, MONTHLY, YEARLY
            }

        Returns:
            dict: { order_tracking_id, merchant_reference, redirect_url, status }

        Note:
            Redirect the customer to redirect_url, or embed it as an iframe.
            The callback_url and IPN URL will NOT include payment status —
            always call get_transaction_status() once redirected back.
        """
        body = {
            'id':              order_id or self._generate_order_id(),
            'currency':        currency,
            'amount':          amount,
            'description':     description[:100],
            'callback_url':    callback_url,
            'notification_id': notification_id,
            'billing_address': billing_address,
        }
        if cancellation_url: body['cancellation_url']     = cancellation_url
        if branch:           body['branch']               = branch
        if redirect_mode:    body['redirect_mode']        = redirect_mode
        if account_number:   body['account_number']       = account_number
        if subscription_details:
            body['subscription_details'] = subscription_details

        return self._post('/api/Transactions/SubmitOrderRequest', body)

    def get_transaction_status(self, order_tracking_id: str) -> dict:
        """
        Get the payment status of an order.

        Call this from BOTH your callback URL handler and your IPN handler.
        The callback/IPN params do NOT include payment status for security reasons.

        Args:
            order_tracking_id: Pesapal's unique order ID (from submit_order response
                               or from callback/IPN params as OrderTrackingId)

        Returns:
            dict with keys:
                payment_method, amount, created_date, confirmation_code,
                payment_status_description (INVALID/COMPLETED/FAILED/REVERSED),
                status_code (0=INVALID, 1=COMPLETED, 2=FAILED, 3=REVERSED),
                merchant_reference, currency, payment_account, description,
                subscription_transaction_info (present for recurring payments)

        Important:
            Store confirmation_code — you'll need it for refund requests.
        """
        return self._get(
            '/api/Transactions/GetTransactionStatus',
            params={'orderTrackingId': order_tracking_id},
        )

    # ── Refund ────────────────────────────────────────────────────────────────

    def request_refund(
        self,
        confirmation_code: str,
        amount: float,
        username: str,
        remarks: str,
    ) -> dict:
        """
        Request a refund for a completed payment.

        Constraints:
            - Only COMPLETED payments can be refunded
            - Cards: partial or full refund
            - Mobile money: full refund only
            - Only ONE refund per payment allowed
            - Refund processed in original currency

        Args:
            confirmation_code: The confirmation_code from get_transaction_status()
            amount:            Amount to refund (cannot exceed original amount)
            username:          Name of person initiating the refund
            remarks:           Reason for the refund

        Returns:
            dict: { status, message }
            status '200' = refund received and being processed (not yet effected)
            status '500' = refund rejected
        """
        return self._post('/api/Transactions/RefundRequest', {
            'confirmation_code': confirmation_code,
            'amount':            str(amount),
            'username':          username,
            'remarks':           remarks,
        })

    # ── Cancellation ──────────────────────────────────────────────────────────

    def cancel_order(self, order_tracking_id: str) -> dict:
        """
        Cancel a pending or failed order.

        Constraints:
            - Only PENDING or FAILED orders can be cancelled
            - Cannot cancel COMPLETED payments (use request_refund instead)
            - Only ONE cancellation per order

        Args:
            order_tracking_id: Pesapal's order tracking ID from submit_order()

        Returns:
            dict: { status, message }
            status '200' = cancelled successfully
            status '500' = cancellation failed
        """
        return self._post('/api/Transactions/CancelOrder', {
            'order_tracking_id': order_tracking_id,
        })

    # ── Helpers ───────────────────────────────────────────────────────────────

    @staticmethod
    def _generate_order_id() -> str:
        """Generate a unique order ID safe for Pesapal (alphanumeric + dashes, max 50 chars)."""
        return str(uuid.uuid4())[:36]

    @staticmethod
    def build_ipn_response(
        order_tracking_id: str,
        merchant_reference: str,
        notification_type: str = 'IPNCHANGE',
        status: int = 200,
    ) -> dict:
        """
        Build the JSON response your IPN endpoint must return to Pesapal.

        Args:
            order_tracking_id:  From the IPN request params (OrderTrackingId)
            merchant_reference: From the IPN request params (OrderMerchantReference)
            notification_type:  'IPNCHANGE' for regular, 'RECURRING' for recurring
            status:             200 = processed OK, 500 = error processing

        Returns:
            dict to return as JSON from your IPN endpoint
        """
        return {
            'orderNotificationType':   notification_type,
            'orderTrackingId':         order_tracking_id,
            'orderMerchantReference':  merchant_reference,
            'status':                  status,
        }
```

---

## Usage Example

```python
from pesapal import PesapalClient, PesapalError

client = PesapalClient('your_consumer_key', 'your_consumer_secret', sandbox=True)

try:
    # Step 1: Register IPN URL (do this once, store ipn_id)
    ipn = client.register_ipn(
        url='https://yourapp.com/ipn/pesapal',
        notification_type='POST',
    )
    notification_id = ipn['ipn_id']
    print(f"IPN registered: {notification_id}")
    # Store notification_id in your config/database

    # Step 2: Check existing IPNs (optional)
    ipns = client.get_ipn_list()
    for i in ipns:
        print(f"  IPN: {i['url']} — {i['ipn_id']}")

    # Step 3: Submit an order
    order = client.submit_order(
        amount=50000.00,
        currency='UGX',
        description='Order #1042 — Premium Plan',
        notification_id=notification_id,
        callback_url='https://yourapp.com/payments/callback',
        cancellation_url='https://yourapp.com/payments/cancelled',
        billing_address={
            'email_address': 'john@example.com',
            'phone_number':  '256770691484',
            'country_code':  'UG',
            'first_name':    'John',
            'last_name':     'Doe',
        },
    )
    print(f"Order created: {order['order_tracking_id']}")
    print(f"Redirect customer to: {order['redirect_url']}")
    # Store order['order_tracking_id'] in your database against this order

    # Step 4: Check transaction status (call this from your callback & IPN handler)
    order_tracking_id = order['order_tracking_id']
    status = client.get_transaction_status(order_tracking_id)
    print(f"Payment status: {status['payment_status_description']}")
    print(f"Amount: {status['amount']} {status['currency']}")
    print(f"Confirmation code: {status.get('confirmation_code')}")
    # Store confirmation_code — needed for refunds

    # Step 5: Refund (if needed)
    if status['status_code'] == 1:  # COMPLETED
        refund = client.request_refund(
            confirmation_code=status['confirmation_code'],
            amount=50000.00,
            username='Admin',
            remarks='Customer requested cancellation',
        )
        print(f"Refund status: {refund['message']}")

    # Step 6: Cancel order (for PENDING or FAILED only)
    # cancel = client.cancel_order(order_tracking_id)
    # print(cancel['message'])

except PesapalError as e:
    print(f"Pesapal error [{e.code}]: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
```

---

## Recurring Payment Example

```python
order = client.submit_order(
    amount=29000.00,
    currency='UGX',
    description='Monthly Subscription — Basic Plan',
    notification_id=notification_id,
    callback_url='https://yourapp.com/payments/callback',
    billing_address={
        'email_address': 'jane@example.com',
        'country_code':  'UG',
        'first_name':    'Jane',
        'last_name':     'Doe',
    },
    account_number='SUB-CUST-001',  # Enables recurring opt-in
    subscription_details={
        'start_date': '01-04-2024',
        'end_date':   '31-03-2025',
        'frequency':  'MONTHLY',
    },
)
```

---

## IPN Handler — Flask

```python
from flask import Flask, request, jsonify
from pesapal import PesapalClient

app = Flask(__name__)
client = PesapalClient('your_key', 'your_secret')

@app.route('/ipn/pesapal', methods=['GET', 'POST'])
def ipn_handler():
    # Pesapal sends params as query string (GET) or JSON body (POST)
    if request.method == 'GET':
        tracking_id       = request.args.get('OrderTrackingId')
        merchant_ref      = request.args.get('OrderMerchantReference')
        notification_type = request.args.get('OrderNotificationType')
    else:
        data              = request.json or {}
        tracking_id       = data.get('OrderTrackingId')
        merchant_ref      = data.get('OrderMerchantReference')
        notification_type = data.get('OrderNotificationType')

    try:
        # Always fetch the actual payment status
        status = client.get_transaction_status(tracking_id)
        payment_status = status['payment_status_description']  # COMPLETED, FAILED, etc.

        # Update your database
        # Order.query.filter_by(tracking_id=tracking_id).update({'status': payment_status})
        # db.session.commit()

        # Respond to Pesapal confirming receipt
        return jsonify(client.build_ipn_response(
            order_tracking_id=tracking_id,
            merchant_reference=merchant_ref,
            notification_type=notification_type or 'IPNCHANGE',
            status=200,
        ))

    except Exception as e:
        print(f"IPN error: {e}")
        return jsonify(client.build_ipn_response(
            order_tracking_id=tracking_id,
            merchant_reference=merchant_ref,
            status=500,
        ))


@app.route('/payments/callback')
def callback_handler():
    # Extract params appended by Pesapal to callback URL
    tracking_id  = request.args.get('OrderTrackingId')
    merchant_ref = request.args.get('OrderMerchantReference')

    # Fetch actual payment status (callback params don't include status)
    status = client.get_transaction_status(tracking_id)

    # Redirect to your results page — do NOT return JSON here
    if status['status_code'] == 1:  # COMPLETED
        return redirect(f"/orders/{merchant_ref}/success")
    else:
        return redirect(f"/orders/{merchant_ref}/failed")


if __name__ == '__main__':
    app.run(port=5000)
```

## IPN Handler — Django

```python
# views.py
from django.http import JsonResponse
from django.views import View
from django.views.decorators.csrf import csrf_exempt
from django.utils.decorators import method_decorator

@method_decorator(csrf_exempt, name='dispatch')
class PesapalIPNView(View):
    def get(self, request):
        return self._handle(request.GET)

    def post(self, request):
        import json
        try:
            data = json.loads(request.body)
        except Exception:
            data = request.POST
        return self._handle(data)

    def _handle(self, params):
        tracking_id  = params.get('OrderTrackingId')
        merchant_ref = params.get('OrderMerchantReference')
        notif_type   = params.get('OrderNotificationType', 'IPNCHANGE')

        try:
            status = client.get_transaction_status(tracking_id)
            # Update your order in the DB...
            return JsonResponse(client.build_ipn_response(tracking_id, merchant_ref, notif_type, 200))
        except Exception as e:
            return JsonResponse(client.build_ipn_response(tracking_id, merchant_ref, notif_type, 500))
```