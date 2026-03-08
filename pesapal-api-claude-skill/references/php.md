# Pesapal API 3.0 — PHP Integration Module

Complete PHP class. Requirements: `composer require guzzlehttp/guzzle`

```php
<?php
// Pesapal.php
// Complete Pesapal API 3.0 integration module
// Requirements: composer require guzzlehttp/guzzle

namespace App\Services;

use GuzzleHttp\Client;
use GuzzleHttp\Exception\RequestException;
use DateTime;
use DateTimeZone;

class PesapalException extends \RuntimeException
{
    public ?string $errorCode;
    public ?string $errorType;

    public function __construct(string $message, ?string $code = null, ?string $type = null)
    {
        parent::__construct($message);
        $this->errorCode = $code;
        $this->errorType = $type;
    }
}

class PesapalClient
{
    private const LIVE_URL    = 'https://pay.pesapal.com/v3';
    private const SANDBOX_URL = 'https://cybqa.pesapal.com/pesapalv3';

    private Client  $http;
    private string  $baseUrl;
    private string  $consumerKey;
    private string  $consumerSecret;
    private ?string $token        = null;
    private ?DateTime $tokenExpiry = null;

    /**
     * @param string $consumerKey    Your Pesapal consumer key
     * @param string $consumerSecret Your Pesapal consumer secret
     * @param bool   $sandbox        Use sandbox environment (default: false)
     */
    public function __construct(string $consumerKey, string $consumerSecret, bool $sandbox = false)
    {
        $this->baseUrl        = $sandbox ? self::SANDBOX_URL : self::LIVE_URL;
        $this->consumerKey    = $consumerKey;
        $this->consumerSecret = $consumerSecret;
        $this->http           = new Client(['timeout' => 30]);
    }

    // ── Token Management ───────────────────────────────────────────────────────

    private function getToken(): string
    {
        $now = new DateTime('now', new DateTimeZone('UTC'));
        // Refresh if expired or within 60 seconds of expiry
        if ($this->token === null || $this->tokenExpiry === null ||
            ($this->tokenExpiry->getTimestamp() - $now->getTimestamp()) < 60
        ) {
            $this->refreshToken();
        }
        return $this->token;
    }

    private function refreshToken(): void
    {
        $url = $this->baseUrl . '/api/Auth/RequestToken';
        try {
            $response = $this->http->post($url, [
                'headers' => ['Accept' => 'application/json', 'Content-Type' => 'application/json'],
                'json'    => ['consumer_key' => $this->consumerKey, 'consumer_secret' => $this->consumerSecret],
            ]);
            $data = json_decode($response->getBody(), true);
        } catch (RequestException $e) {
            throw new PesapalException("Network error during authentication: " . $e->getMessage());
        }

        if (!empty($data['error'])) {
            $err = $data['error'];
            throw new PesapalException($err['message'] ?? 'Auth failed', $err['code'] ?? null, $err['type'] ?? null);
        }

        $this->token       = $data['token'];
        $this->tokenExpiry = new DateTime($data['expiryDate'], new DateTimeZone('UTC'));
    }

    private function headers(): array
    {
        return [
            'Authorization' => 'Bearer ' . $this->getToken(),
            'Accept'        => 'application/json',
            'Content-Type'  => 'application/json',
        ];
    }

    // ── Internal request helpers ───────────────────────────────────────────────

    private function post(string $endpoint, array $body): array
    {
        $url = $this->baseUrl . $endpoint;
        try {
            $response = $this->http->post($url, ['headers' => $this->headers(), 'json' => $body]);
            $data     = json_decode($response->getBody(), true);
        } catch (RequestException $e) {
            $body = $e->hasResponse() ? json_decode($e->getResponse()->getBody(), true) : null;
            $err  = $body['error'] ?? null;
            throw new PesapalException(
                $err['message'] ?? $e->getMessage(),
                $err['code']    ?? null,
                $err['type']    ?? null,
            );
        }

        if (!empty($data['error'])) {
            $err = $data['error'];
            throw new PesapalException($err['message'] ?? 'API error', $err['code'] ?? null, $err['type'] ?? null);
        }
        return $data;
    }

    private function get(string $endpoint, array $params = []): array
    {
        $url = $this->baseUrl . $endpoint . ($params ? '?' . http_build_query($params) : '');
        try {
            $response = $this->http->get($url, ['headers' => $this->headers()]);
            $data     = json_decode($response->getBody(), true);
        } catch (RequestException $e) {
            throw new PesapalException("Network error: " . $e->getMessage());
        }

        if (!empty($data['error'])) {
            $err = $data['error'];
            throw new PesapalException($err['message'] ?? 'API error', $err['code'] ?? null, $err['type'] ?? null);
        }
        return $data;
    }

    // ── IPN Management ─────────────────────────────────────────────────────────

    /**
     * Register an IPN (Instant Payment Notification) URL.
     * Do this ONCE and store the returned ipn_id as your notification_id.
     *
     * @param string $url              Your publicly accessible IPN endpoint
     * @param string $notificationType HTTP method: 'GET' or 'POST'
     * @return array { url, created_date, ipn_id, ipn_status, ipn_status_description }
     */
    public function registerIPN(string $url, string $notificationType = 'GET'): array
    {
        return $this->post('/api/URLSetup/RegisterIPN', [
            'url'                   => $url,
            'ipn_notification_type' => strtoupper($notificationType),
        ]);
    }

    /**
     * Get all registered IPN URLs for this merchant account.
     * @return array[]
     */
    public function getIPNList(): array
    {
        return $this->get('/api/URLSetup/GetIpnList');
    }

    // ── Order / Payment ────────────────────────────────────────────────────────

    /**
     * Create a payment order and get a redirect URL for the customer.
     *
     * @param float       $amount              Amount to charge
     * @param string      $currency            ISO currency code e.g. 'UGX', 'KES'
     * @param string      $description         Order description (max 100 chars)
     * @param string      $notificationId      IPN ID from registerIPN() — required
     * @param string      $callbackUrl         URL Pesapal redirects customer to after payment
     * @param array       $billingAddress      Customer details array
     * @param string|null $orderId             Unique order ref (auto-generated if null)
     * @param string|null $cancellationUrl     URL if customer cancels
     * @param string|null $branch              Branch/store name
     * @param string|null $redirectMode        'TOP_WINDOW' or 'PARENT_WINDOW'
     * @param string|null $accountNumber       Enables recurring payment opt-in
     * @param array|null  $subscriptionDetails Pre-filled recurring details
     *
     * billingAddress: ['email_address' => '', 'phone_number' => '', 'country_code' => 'UG',
     *                  'first_name' => '', 'last_name' => '', 'line_1' => '', 'city' => '']
     *
     * subscriptionDetails: ['start_date' => 'dd-MM-yyyy', 'end_date' => 'dd-MM-yyyy',
     *                        'frequency' => 'MONTHLY'] // DAILY|WEEKLY|MONTHLY|YEARLY
     *
     * @return array { order_tracking_id, merchant_reference, redirect_url, status }
     */
    public function submitOrder(
        float   $amount,
        string  $currency,
        string  $description,
        string  $notificationId,
        string  $callbackUrl,
        array   $billingAddress,
        ?string $orderId            = null,
        ?string $cancellationUrl    = null,
        ?string $branch             = null,
        ?string $redirectMode       = null,
        ?string $accountNumber      = null,
        ?array  $subscriptionDetails = null,
    ): array {
        $body = [
            'id'              => $orderId ?? $this->generateOrderId(),
            'currency'        => $currency,
            'amount'          => $amount,
            'description'     => substr($description, 0, 100),
            'callback_url'    => $callbackUrl,
            'notification_id' => $notificationId,
            'billing_address' => $billingAddress,
        ];
        if ($cancellationUrl)     $body['cancellation_url']     = $cancellationUrl;
        if ($branch)              $body['branch']               = $branch;
        if ($redirectMode)        $body['redirect_mode']        = $redirectMode;
        if ($accountNumber)       $body['account_number']       = $accountNumber;
        if ($subscriptionDetails) $body['subscription_details'] = $subscriptionDetails;

        return $this->post('/api/Transactions/SubmitOrderRequest', $body);
    }

    /**
     * Get the payment status of an order.
     * Call this from BOTH callback and IPN handlers — Pesapal does not include
     * status in callback/IPN params for security.
     *
     * @param string $orderTrackingId Pesapal's order tracking ID
     * @return array { payment_method, amount, payment_status_description, status_code,
     *                 confirmation_code, merchant_reference, currency, ... }
     *   status_code: 0=INVALID, 1=COMPLETED, 2=FAILED, 3=REVERSED
     */
    public function getTransactionStatus(string $orderTrackingId): array
    {
        return $this->get('/api/Transactions/GetTransactionStatus', [
            'orderTrackingId' => $orderTrackingId,
        ]);
    }

    // ── Refund ─────────────────────────────────────────────────────────────────

    /**
     * Request a refund for a completed payment.
     *
     * @param string $confirmationCode From getTransactionStatus() response
     * @param float  $amount           Amount to refund
     * @param string $username         Name of person initiating the refund
     * @param string $remarks          Reason for the refund
     * @return array { status, message }
     */
    public function requestRefund(
        string $confirmationCode,
        float  $amount,
        string $username,
        string $remarks,
    ): array {
        return $this->post('/api/Transactions/RefundRequest', [
            'confirmation_code' => $confirmationCode,
            'amount'            => (string) $amount,
            'username'          => $username,
            'remarks'           => $remarks,
        ]);
    }

    // ── Cancellation ───────────────────────────────────────────────────────────

    /**
     * Cancel a pending or failed order.
     * Cannot cancel completed payments — use requestRefund() instead.
     *
     * @param string $orderTrackingId Pesapal's order tracking ID
     * @return array { status, message }
     */
    public function cancelOrder(string $orderTrackingId): array
    {
        return $this->post('/api/Transactions/CancelOrder', [
            'order_tracking_id' => $orderTrackingId,
        ]);
    }

    // ── Helpers ────────────────────────────────────────────────────────────────

    private function generateOrderId(): string
    {
        return sprintf('%s-%s', date('Ymd'), substr(str_replace('-', '', (string)(\Ramsey\Uuid\Uuid::uuid4())), 0, 20));
    }

    /**
     * Build the JSON response your IPN endpoint must return to Pesapal.
     *
     * @param string $orderTrackingId
     * @param string $merchantReference
     * @param string $notificationType  'IPNCHANGE' or 'RECURRING'
     * @param int    $status            200 = OK, 500 = error
     */
    public static function buildIPNResponse(
        string $orderTrackingId,
        string $merchantReference,
        string $notificationType = 'IPNCHANGE',
        int    $status = 200,
    ): array {
        return [
            'orderNotificationType'  => $notificationType,
            'orderTrackingId'        => $orderTrackingId,
            'orderMerchantReference' => $merchantReference,
            'status'                 => $status,
        ];
    }
}
```

---

## Usage Example

```php
<?php
require 'vendor/autoload.php';

use App\Services\PesapalClient;
use App\Services\PesapalException;

$client = new PesapalClient('your_consumer_key', 'your_consumer_secret', sandbox: true);

try {
    // Step 1: Register IPN URL (once, store ipn_id)
    $ipn            = $client->registerIPN('https://yourapp.com/ipn/pesapal', 'POST');
    $notificationId = $ipn['ipn_id'];
    echo "IPN ID: {$notificationId}\n";

    // Step 2: Submit order
    $order = $client->submitOrder(
        amount:         50000.00,
        currency:       'UGX',
        description:    'Order #1042 — Premium Plan',
        notificationId: $notificationId,
        callbackUrl:    'https://yourapp.com/payments/callback',
        billingAddress: [
            'email_address' => 'john@example.com',
            'phone_number'  => '256770691484',
            'country_code'  => 'UG',
            'first_name'    => 'John',
            'last_name'     => 'Doe',
        ],
        cancellationUrl: 'https://yourapp.com/payments/cancelled',
    );
    echo "Redirect to: {$order['redirect_url']}\n";
    // Store $order['order_tracking_id'] in your database

    // Step 3: Check status (call from callback & IPN)
    $status = $client->getTransactionStatus($order['order_tracking_id']);
    echo "Status: {$status['payment_status_description']}\n";
    // Store $status['confirmation_code'] — needed for refunds

    // Refund
    if ($status['status_code'] === 1) { // COMPLETED
        $refund = $client->requestRefund(
            confirmationCode: $status['confirmation_code'],
            amount:           50000.00,
            username:         'Admin',
            remarks:          'Customer requested cancellation',
        );
        echo "Refund: {$refund['message']}\n";
    }

} catch (PesapalException $e) {
    echo "Pesapal error [{$e->errorCode}]: {$e->getMessage()}\n";
} catch (\Exception $e) {
    echo "Unexpected error: {$e->getMessage()}\n";
}
```

---

## IPN Handler — Laravel

```php
<?php
// routes/api.php
Route::match(['get', 'post'], '/ipn/pesapal', [PesapalIPNController::class, 'handle']);
Route::get('/payments/callback', [PesapalIPNController::class, 'callback']);

// app/Http/Controllers/PesapalIPNController.php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Services\PesapalClient;

class PesapalIPNController extends Controller
{
    private PesapalClient $client;

    public function __construct()
    {
        $this->client = new PesapalClient(
            config('services.pesapal.key'),
            config('services.pesapal.secret'),
        );
    }

    public function handle(Request $request)
    {
        $trackingId  = $request->input('OrderTrackingId');
        $merchantRef = $request->input('OrderMerchantReference');
        $notifType   = $request->input('OrderNotificationType', 'IPNCHANGE');

        try {
            $status = $this->client->getTransactionStatus($trackingId);
            // Update your order in DB
            // Order::where('tracking_id', $trackingId)->update(['status' => $status['payment_status_description']]);

            return response()->json(
                PesapalClient::buildIPNResponse($trackingId, $merchantRef, $notifType, 200)
            );
        } catch (\Exception $e) {
            return response()->json(
                PesapalClient::buildIPNResponse($trackingId, $merchantRef, $notifType, 500)
            );
        }
    }

    public function callback(Request $request)
    {
        $trackingId  = $request->query('OrderTrackingId');
        $merchantRef = $request->query('OrderMerchantReference');

        // Fetch actual payment status
        $status = $this->client->getTransactionStatus($trackingId);

        // Redirect customer — do NOT return JSON from callback
        if ($status['status_code'] === 1) {
            return redirect()->route('orders.success', ['ref' => $merchantRef]);
        }
        return redirect()->route('orders.failed', ['ref' => $merchantRef]);
    }
}
```

## Disable CSRF for IPN Endpoint

```php
// app/Http/Middleware/VerifyCsrfToken.php
protected $except = [
    'api/ipn/pesapal',
];
```

## Config (config/services.php)

```php
'pesapal' => [
    'key'    => env('PESAPAL_CONSUMER_KEY'),
    'secret' => env('PESAPAL_CONSUMER_SECRET'),
    'sandbox' => env('PESAPAL_SANDBOX', false),
],
```