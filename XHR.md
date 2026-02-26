# XHR

The `XHR` class is a JSON API response builder with built-in CORS and Cross-Origin Resource Policy support. It provides a structured, consistent response format for AJAX endpoints and automatically handles HTTP headers, content encoding, and output.

## CORS Constants

| Constant | Value | Description |
| --- | --- | --- |
| `CORP_SAME_SITE` | `'same-site'` | Allow requests from the same site (scheme + eTLD+1) |
| `CORP_SAME_ORIGIN` | `'same-origin'` | Allow requests from the same origin only |
| `CORP_CROSS_ORIGIN` | `'cross-origin'` | Allow cross-origin requests (default) |

## Constructor

```php
new XHR(bool $returnAsArray = false)
```

When `$returnAsArray` is `false` (default), `send()` outputs the JSON response and terminates execution. When `true`, `send()` returns the response as a PHP array instead of outputting it — useful for testing or embedding.

## Methods

| Method | Return | Description |
| --- | --- | --- |
| `allowOrigin(string $origin)` | `XHR` | Set the `Access-Control-Allow-Origin` header. Accepts `'*'` or comma-separated origins. |
| `corp(string $type)` | `XHR` | Set the Cross-Origin Resource Policy header |
| `data($dataset)` | `XHR` | Set the main response content (the `response` field) |
| `set(string $name, $dataset)` | `XHR` | Set a named parameter in the `params` object |
| `send(bool $success = true, string $message = '')` | `mixed` | Output JSON response (or return array if `returnAsArray` is true) |
| `onComplete(callable $closure)` | `XHR` | Register a callback to execute after the response is sent |

## Response Format

Every response follows this JSON structure:

```json
{
    "result":    true | false,
    "hash":      "unique-request-hash",
    "timestamp": 1739712000,
    "response":  /* mixed →the main content from data() */,
    "message":   "optional status message",
    "params":    { /* named parameters from set() */ }
}
```

The `hash` is a unique identifier generated per `XHR` instance. The `message` and `params` fields are only included when non-empty.

## Usage in Controller

A complete example returning API data from a module route handler:

```php
use Razy\XHR;

// Inside a Controller route method
public function apiGetUsers(): void
{
    $xhr = new XHR();

    $users = [
        ['id' => 1, 'name' => 'Alice'],
        ['id' => 2, 'name' => 'Bob'],
    ];

    $xhr->data($users)
        ->set('total', count($users))
        ->set('page', 1)
        ->send(true, 'Users retrieved');
    // Outputs JSON and exits
}
```

The output would be:

```json
{
    "result": true,
    "hash": "a1b2c3d4",
    "timestamp": 1739712000,
    "response": [
        { "id": 1, "name": "Alice" },
        { "id": 2, "name": "Bob" }
    ],
    "message": "Users retrieved",
    "params": { "total": 2, "page": 1 }
}
```

## Error Response

```php
$xhr = new XHR();

try {
    $result = $this->processOrder($orderId);
    $xhr->data($result)->send(true);
} catch (Exception $e) {
    $xhr->send(false, $e->getMessage());
}
```

## CORS Configuration

Set allowed origins for cross-origin requests:

```php
$xhr = new XHR();

// Allow all origins
$xhr->allowOrigin('*');

// Allow specific origins (comma-separated)
$xhr->allowOrigin('https://app.example.com,https://admin.example.com');

// Set Cross-Origin Resource Policy
$xhr->corp(XHR::CORP_SAME_ORIGIN);

$xhr->data(['status' => 'ok'])->send();
```

## Post-Send Callback

Use `onComplete()` to register a callback that runs after the JSON response is output — useful for logging or cleanup:

```php
$xhr = new XHR();
$xhr->onComplete(function() {
    // Runs after response is sent, before exit
    error_log('API response delivered at ' . date('c'));
});

$xhr->data(['status' => 'ok'])->send();
```

[[← PreviousTemplate Engine|Template-Engine]]
[[Next → SSE|SSE]]
