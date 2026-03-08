# Ssentezo API — PHP Integration Module

Generate this complete PHP class. Requires: `composer require guzzlehttp/guzzle ramsey/uuid`.

```php
<?php
// SsentezoClient.php
// Complete Ssentezo Wallet API integration
// Requirements: composer require guzzlehttp/guzzle ramsey/uuid

namespace App\Services;

use GuzzleHttp\Client;
use GuzzleHttp\Exception\RequestException;
use Ramsey\Uuid\Uuid;

class SsentezoException extends \RuntimeException
{
    public string $errorCode;
    public int $statusCode;

    public function __construct(string $errorCode, string $message, int $statusCode = 0)
    {
        parent::__construct($message);
        $this->errorCode = $errorCode;
        $this->statusCode = $statusCode;
    }
}

class SsentezoClient
{
    private const LIVE_URL    = 'https://wallet.ssentezo.com/api';
    private const SANDBOX_URL = 'https://devwallet.ssentezo.com/api';

    private Client $http;
    private string $baseUrl;
    private string $authHeader;

    /**
     * @param string $apiUser  Your Ssentezo API username
     * @param string $apiKey   Your Ssentezo API key
     * @param bool   $sandbox  Use sandbox environment (default: false)
     */
    public function __construct(string $apiUser, string $apiKey, bool $sandbox = false)
    {
        $this->baseUrl    = $sandbox ? self::SANDBOX_URL : self::LIVE_URL;
        $this->authHeader = 'Basic ' . base64_encode("{$apiUser}:{$apiKey}");
        $this->http       = new Client(['timeout' => 30]);
    }

    // ── Internal request helper ────────────────────────────────────────────

    private function request(string $endpoint, ?array $body = null, int $retries = 3): array
    {
        $url = $this->baseUrl . $endpoint;
        $options = [
            'headers' => [
                'Authorization' => $this->authHeader,
                'Content-Type'  => 'application/json',
            ],
        ];
        if ($body !== null) {
            $options['json'] = $body;
        }

        for ($attempt = 0; $attempt <= $retries; $attempt++) {
            try {
                $response = $this->http->post($url, $options);
                $data     = json_decode($response->getBody(), true);

                if (($data['response'] ?? '') === 'ERROR') {
                    $error = $data['error'] ?? [];
                    throw new SsentezoException(
                        $error['code'] ?? 'API_ERROR',
                        $error['message'] ?? json_encode($error),
                        $response->getStatusCode()
                    );
                }

                return $data['data'] ?? [];

            } catch (RequestException $e) {
                $statusCode = $e->getResponse()?->getStatusCode() ?? 0;

                if ($statusCode === 429) {
                    if ($attempt === $retries) {
                        throw new SsentezoException('RATE_LIMIT_EXCEEDED', 'Rate limit exceeded after retries', 429);
                    }
                    sleep(2 ** $attempt);
                    continue;
                }

                // Try to parse error body
                if ($e->hasResponse()) {
                    $body = json_decode($e->getResponse()->getBody(), true);
                    $error = $body['error'] ?? [];
                    throw new SsentezoException(
                        $error['code'] ?? 'HTTP_ERROR',
                        $error['message'] ?? $e->getMessage(),
                        $statusCode
                    );
                }

                throw new SsentezoException('NETWORK_ERROR', $e->getMessage());
            }
        }

        throw new SsentezoException('MAX_RETRIES', 'Maximum retries reached');
    }

    // ── API Methods ────────────────────────────────────────────────────────

    /**
     * Get current wallet balance.
     *
     * @return array{amount: int, formatted: string, currency: string}
     */
    public function checkBalance(): array
    {
        return $this->request('/acc_balance', ['currency' => 'UGX']);
    }

    /**
     * Verify the name registered to a phone number.
     *
     * @param string $msisdn International format, e.g. "256770691484"
     * @return array{msisdn: string, FirstName: string, Surname: string}
     */
    public function verifyPhone(string $msisdn): array
    {
        return $this->request('/msisdn-verification', ['msisdn' => $msisdn]);
    }

    /**
     * Collect money FROM a mobile money account INTO your wallet (deposit).
     *
     * @param string      $msisdn          Payer's phone in international format
     * @param int         $amount          Amount in UGX (500–7,000,000)
     * @param string      $reason          Description of collection
     * @param string|null $name            Payer's name (optional)
     * @param string|null $successCallback URL to call on success (optional)
     * @param string|null $failureCallback URL to call on failure (optional)
     * @param string|null $externalRef     Unique reference (auto-generated if null)
     */
    public function collectMoney(
        string  $msisdn,
        int     $amount,
        string  $reason,
        ?string $name            = null,
        ?string $successCallback = null,
        ?string $failureCallback = null,
        ?string $externalRef     = null
    ): array {
        $body = [
            'externalReference' => $externalRef ?? Uuid::uuid4()->toString(),
            'msisdn'            => $msisdn,
            'amount'            => $amount,
            'currency'          => 'UGX',
            'reason'            => $reason,
        ];
        if ($name)            $body['name']             = $name;
        if ($successCallback) $body['success_callback'] = $successCallback;
        if ($failureCallback) $body['failure_callback'] = $failureCallback;

        return $this->request('/deposit', $body);
    }

    /**
     * Send money FROM your wallet TO a mobile money account (withdraw).
     *
     * @param string      $msisdn          Recipient's phone in international format
     * @param int         $amount          Amount in UGX (500–7,000,000)
     * @param string      $reason          Description of payment
     * @param string|null $name            Recipient's name (optional)
     * @param string|null $successCallback URL to call on success (optional)
     * @param string|null $failureCallback URL to call on failure (optional)
     * @param string|null $externalRef     Unique reference (auto-generated if null)
     */
    public function sendMoney(
        string  $msisdn,
        int     $amount,
        string  $reason,
        ?string $name            = null,
        ?string $successCallback = null,
        ?string $failureCallback = null,
        ?string $externalRef     = null
    ): array {
        $body = [
            'externalReference' => $externalRef ?? Uuid::uuid4()->toString(),
            'msisdn'            => $msisdn,
            'amount'            => $amount,
            'currency'          => 'UGX',
            'reason'            => $reason,
        ];
        if ($name)            $body['name']             = $name;
        if ($successCallback) $body['success_callback'] = $successCallback;
        if ($failureCallback) $body['failure_callback'] = $failureCallback;

        return $this->request('/withdraw', $body);
    }

    /**
     * Check the status of a mobile money transaction.
     *
     * @param string $externalReference The ref used when creating the transaction
     */
    public function getTransactionStatus(string $externalReference): array
    {
        return $this->request("/get_status/{$externalReference}");
    }

    /**
     * Poll transaction status until it resolves or times out.
     *
     * @param string $externalReference
     * @param int    $intervalSeconds   Seconds between polls (default: 8)
     * @param int    $maxAttempts       Max number of polls (default: 12)
     */
    public function pollTransactionStatus(
        string $externalReference,
        int    $intervalSeconds = 8,
        int    $maxAttempts     = 12
    ): array {
        for ($i = 0; $i < $maxAttempts; $i++) {
            $result = $this->getTransactionStatus($externalReference);
            if (($result['transactionStatus'] ?? '') !== 'PENDING') {
                return $result;
            }
            if ($i < $maxAttempts - 1) {
                sleep($intervalSeconds);
            }
        }
        throw new SsentezoException('POLL_TIMEOUT', "Transaction still PENDING after {$maxAttempts} attempts");
    }

    /**
     * Get list of supported banks.
     *
     * @return array<array{id: int, bank_name: string, address: string, swift_code: string}>
     */
    public function getBanks(): array
    {
        $data = $this->request('/push-to-bank/get-banks');
        return $data['banks'] ?? [];
    }

    /**
     * Transfer money from your wallet to a bank account.
     *
     * @param int         $bankId        Bank ID from getBanks()
     * @param string      $accountName   Account holder name
     * @param string      $accountNumber Bank account number
     * @param int         $amount        Amount in UGX (minimum 50,000)
     * @param string      $reason        Transaction narration
     * @param string|null $externalRef   Unique reference (auto-generated if null)
     */
    public function bankTransfer(
        int     $bankId,
        string  $accountName,
        string  $accountNumber,
        int     $amount,
        string  $reason,
        ?string $externalRef = null
    ): array {
        return $this->request('/push-to-bank/request-bank-transfer', [
            'external_reference' => $externalRef ?? Uuid::uuid4()->toString(),
            'bank_id'            => $bankId,
            'account_name'       => $accountName,
            'account_number'     => $accountNumber,
            'amount'             => (string) $amount,
            'reason'             => $reason,
        ]);
    }

    /**
     * Check the status of a bank transfer.
     *
     * @param string $externalReference The ref used when creating the bank transfer
     */
    public function getBankTransferStatus(string $externalReference): array
    {
        return $this->request('/push-to-bank/check-bank-transfer-status', [
            'external_reference' => $externalReference,
        ]);
    }
}
```

## Usage Example

```php
<?php
require 'vendor/autoload.php';

use App\Services\SsentezoClient;
use App\Services\SsentezoException;

$client = new SsentezoClient('your_api_user', 'your_api_key', sandbox: true);

try {
    // Check balance
    $balance = $client->checkBalance();
    echo "Balance: UGX {$balance['formatted']}\n";

    // Verify phone before transacting
    $holder = $client->verifyPhone('256770691484');
    echo "Phone registered to: {$holder['FirstName']} {$holder['Surname']}\n";

    // Collect money
    $collection = $client->collectMoney(
        msisdn: '256770691484',
        amount: 5000,
        reason: 'Payment for Order #1042',
        successCallback: 'https://yourapp.com/callbacks/success',
        failureCallback: 'https://yourapp.com/callbacks/failure',
    );
    echo "Collection initiated: {$collection['ssentezoWalletReference']}\n";

    // Poll status (if not using callbacks)
    $final = $client->pollTransactionStatus($collection['externalReference']);
    echo "Final status: {$final['transactionStatus']}\n";

    // Bank transfer
    $banks   = $client->getBanks();
    $stanbic = array_values(array_filter($banks, fn($b) => $b['bank_name'] === 'Stanbic Bank'))[0];
    $transfer = $client->bankTransfer(
        bankId: $stanbic['id'],
        accountName: 'Jane Doe',
        accountNumber: '9030012345678',
        amount: 50000,
        reason: 'Salary payment',
    );
    echo "Bank transfer initiated: {$transfer['ssentezoWalletReference']}\n";

} catch (SsentezoException $e) {
    echo "Ssentezo error [{$e->errorCode}]: {$e->getMessage()}\n";
} catch (\Exception $e) {
    echo "Unexpected error: {$e->getMessage()}\n";
}
```

## Callback Endpoint Example (Laravel)

```php
<?php
// routes/api.php
Route::post('/callbacks/ssentezo/success', [SsentezoCallbackController::class, 'handle']);
Route::post('/callbacks/ssentezo/failure', [SsentezoCallbackController::class, 'handle']);

// app/Http/Controllers/SsentezoCallbackController.php
namespace App\Http\Controllers;

use Illuminate\Http\Request;

class SsentezoCallbackController extends Controller
{
    public function handle(Request $request)
    {
        $data            = $request->input('data', []);
        $externalRef     = $data['externalReference'] ?? null;
        $status          = $data['transactionStatus'] ?? null;
        $walletReference = $data['ssentezoWalletReference'] ?? null;

        // Respond quickly — update DB asynchronously if needed
        // Order::where('ref', $externalRef)->update(['status' => $status]);

        return response()->noContent(); // HTTP 200
    }
}
```

## Middleware to Disable CSRF for Callbacks

```php
// app/Http/Middleware/VerifyCsrfToken.php
protected $except = [
    'api/callbacks/ssentezo/*',
];
```