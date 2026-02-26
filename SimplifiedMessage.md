# SimplifiedMessage



`SimplifiedMessage` implements a STOMP-like text protocol for structured inter-process communication. It provides a lightweight, human-readable wire format for exchanging commands, headers, and body content between processes.



## Message Format



Messages follow a simple text-based wire format with a command line, key-value headers, and an optional body terminated by a null character:



```

COMMAND\r\n

key:value\r\n

key:value\r\n

\r\n

body content\0\r\n

```



The command is always uppercase. Headers are colon-separated key-value pairs. An empty line separates headers from the body. The body ends with a null byte (`\0`) followed by `\r\n`.



## Constructor



```php

new SimplifiedMessage(string $command)

```



Creates a new message with the given command. The command is validated against `/[a-z]\w*/i` and automatically uppercased. Throws an `InvalidArgumentException` if the command format is invalid.



```php

use Razy\SimplifiedMessage;



$msg = new SimplifiedMessage('connect');

// Command is stored as 'CONNECT'

```



## Static Methods



### SimplifiedMessage::Fetch(string $message): self



Parses a raw message string into a `SimplifiedMessage` object. Extracts the command, all headers, and the body content from the wire format.



```php

$raw = "CONNECTED\r\nversion:1.2\r\nserver:Razy\r\n\r\nWelcome\0\r\n";

$msg = SimplifiedMessage::Fetch($raw);



echo $msg->getCommand();            // 'CONNECTED'

echo $msg->getHeader('version');    // '1.2'

echo $msg->getBody();               // 'Welcome'

```



### SimplifiedMessage::Encode(string $text): string



Escapes special characters in header values. Backslashes become `\\` and colons become `\c`.



```php

$encoded = SimplifiedMessage::Encode('host:port\\path');

// 'host\cport\\path'

```



### SimplifiedMessage::Decode(string $text): string



Reverses the encoding, restoring `\\` to `\` and `\c` to `:`.



```php

$decoded = SimplifiedMessage::Decode('host\cport\\\\path');

// 'host:port\path'

```



## Instance Methods



| Method | Return | Description |

| --- | --- | --- |

| `getCommand()` | `string` | Get the command string (always uppercase) |

| `setHeader(string $key, string $value)` | `self` | Set a header key-value pair (fluent) |

| `getHeader(string $key)` | `?string` | Get a header value by key, or `null` if not set |

| `setBody(string $value)` | `self` | Set the message body content (fluent) |

| `getBody()` | `string` | Get the message body content |

| `getMessage()` | `string` | Serialize the message to wire format string |



## Usage Examples



### Creating a Message



```php

use Razy\SimplifiedMessage;



$msg = new SimplifiedMessage('send');

$msg->setHeader('destination', '/queue/tasks')

    ->setHeader('content-type', 'application/json')

    ->setBody('{"task": "process", "id": 42}');



// Serialize to wire format

$wire = $msg->getMessage();

// "SEND\r\ndestination:/queue/tasks\r\ncontent-type:application/json\r\n\r\n{\"task\": \"process\", \"id\": 42}\0\r\n"

```



### Parsing a Received Message



```php

// Received from a socket or SSE stream

$raw = $connection->read();



$msg = SimplifiedMessage::Fetch($raw);



switch ($msg->getCommand()) {

    case 'MESSAGE':

        $dest = $msg->getHeader('destination');

        $body = $msg->getBody();

        // Process the message...

        break;

    case 'ERROR':

        $error = $msg->getBody();

        // Handle error...

        break;

}

```



### Encoding/Decoding Values with Special Characters



```php

// Header values containing colons or backslashes must be encoded

$value = 'C:\Users\data:config';

$encoded = SimplifiedMessage::Encode($value);

// 'C\c\\Users\\data\cconfig'



$msg = new SimplifiedMessage('config');

$msg->setHeader('path', $encoded);



// On the receiving end, decode the header value

$decoded = SimplifiedMessage::Decode($msg->getHeader('path'));

// 'C:\Users\data:config'

```



## Use Cases



- **Inter-Process Communication (IPC)** — Exchange structured messages between PHP processes spawned via `ThreadManager`

- **Message Queues** — Build lightweight task queues with command-based routing and header metadata

- **Custom Protocols over SSE** — Send structured messages through Server-Sent Events streams using `getMessage()` as the event data

- **Socket Communication** — Use the wire format over TCP or Unix sockets for real-time bidirectional messaging

- **Worker Coordination** — Coordinate background workers with typed commands and metadata headers



[[← PreviousMailer|Mailer]]

[[Next → FileReader|FileReader]]

