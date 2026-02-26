# SSE (Server-Sent Events)

The `SSE` class provides a simple interface for streaming real-time data from the server to the browser using the Server-Sent Events protocol. It handles response headers, message formatting, heartbeat comments, and proxying SSE streams from external endpoints.

## Constructor

```php
new SSE(int $retry = 3000)
```

Creates a new SSE instance. The `$retry` parameter specifies the reconnection interval (in milliseconds) that the browser will use if the connection is lost.

## Methods

### start()

Initializes the SSE connection by sending the required HTTP headers (`Content-Type: text/event-stream`, `Cache-Control: no-cache`, `Connection: keep-alive`) and the retry interval. Called automatically by `send()` or `comment()` if not already started.

```php
$sse = new SSE(5000);
$sse->start();
```

### send(string $data, ?string $event = null, ?string $id = null)

Sends a data message to the client. Optionally specify a named `$event` type and a message `$id` for last-event tracking.

```php
// Simple data message
$sse->send('Hello, world!');

// Named event with ID
$sse->send(json_encode(['count' => 42]), 'update', 'msg-001');
```

### comment(string $comment = '')

Sends a comment line (prefixed with `:`). Comments are ignored by the browser but keep the connection alive — useful as a heartbeat.

```php
$sse->comment('keepalive');
```

### proxy(string $url, array $headers = [], string $method = 'GET', ?string $body = null, ?int $timeout = null)

Proxies an SSE-capable endpoint using cURL. The response chunks are forwarded to the client in real time via `CURLOPT_WRITEFUNCTION`. Supports custom headers, HTTP methods, request bodies, and timeouts.

```php
$sse->proxy(
    'https://api.example.com/stream',
    ['Authorization: Bearer token123'],
    'POST',
    json_encode(['prompt' => 'Hello']),
    30
);
```

### close()

Sends a closing comment (`: closed`) to signal the end of the stream.

```php
$sse->close();
```

## Basic Example

A simple event loop that sends a timestamp every second:

```php
use Razy\SSE;

$sse = new SSE(3000);
$sse->start();

for ($i = 0; $i < 10; $i++) {
    $data = json_encode([
        'time'  => date('H:i:s'),
        'count' => $i,
    ]);
    $sse->send($data, 'tick', (string)$i);
    sleep(1);
}

$sse->close();
```

## Proxy Mode

Forward an SSE stream from another service (e.g., an AI API) through your PHP endpoint. The cURL `CURLOPT_WRITEFUNCTION` callback flushes each chunk to the client immediately:

```php
use Razy\SSE;

$sse = new SSE();

// Proxy a remote SSE endpoint to the browser
$sse->proxy(
    'https://ai-service.example.com/v1/completions',
    [
        'Authorization: Bearer sk-abc123',
        'Content-Type: application/json',
    ],
    'POST',
    json_encode([
        'model'  => 'gpt-4',
        'prompt' => 'Explain SSE in PHP',
        'stream' => true,
    ]),
    60
);

$sse->close();
```

## Client-Side

Use the browser's native `EventSource` API to listen to your PHP SSE endpoint:

```
// JavaScript
const source = new EventSource('/api/stream');

// Listen for named events
source.addEventListener('tick', (e) => {
    const data = JSON.parse(e.data);
    console.log('Tick:', data.time, data.count);
});

// Listen for generic messages
source.addEventListener('message', (e) => {
    console.log('Message:', e.data);
});

// Handle errors / reconnection
source.addEventListener('error', (e) => {
    console.log('Connection lost, reconnecting...');
});
```

## Keep-Alive

For long-lived connections, send periodic empty comments as a heartbeat to prevent proxies and load balancers from closing idle connections:

```php
use Razy\SSE;

$sse = new SSE();
$sse->start();

while (true) {
    if ($hasNewData) {
        $sse->send($payload, 'update');
    } else {
        // Empty comment as heartbeat
        $sse->comment('');
    }

    if (connection_aborted()) {
        break;
    }
    sleep(1);
}
```

[[← PreviousXHR|XHR]]
[[Next → Mailer|Mailer]]
