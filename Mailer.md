# Mailer



The `Mailer` class is a full-featured SMTP email sender supporting TLS/SSL encryption, file attachments, and asynchronous background sending via `ThreadManager`. It uses direct socket connections to the SMTP server and supports fluent method chaining for composing emails.



## Security Protocols



Use the protocol constants to specify the encryption method via `setProtocol()`:



| Constant | Value | Recommended Port |

| --- | --- | --- |

| `SECURE_NONE` | `''` | 25 |

| `SECURE_TLS` | `'tls'` | 587 |

| `SECURE_TLSv10` | `'tls1.0'` | 587 |

| `SECURE_TLSv11` | `'tls1.1'` | 587 |

| `SECURE_TLSv12` | `'tls1.2'` | 587 |

| `SECURE_SSLv2` | `'sslv2'` | 465 |

| `SECURE_SSLv23` | `'sslv23'` | 465 |

| `SECURE_SSLv3` | `'sslv3'` | 465 |



## Constructor



```php

new Mailer(string $hostname, int $port = 25, int $connectionTimeout = 30, int $responseTimeout = 5, string $origin = '')

```



| Parameter | Type | Default | Description |

| --- | --- | --- | --- |

| `$hostname` | `string` | — | SMTP server hostname |

| `$port` | `int` | `25` | SMTP server port |

| `$connectionTimeout` | `int` | `30` | Connection timeout in seconds |

| `$responseTimeout` | `int` | `5` | Response read timeout in seconds |

| `$origin` | `string` | `''` | EHLO origin hostname (defaults to `gethostname()`) |



## Composing Email



| Method | Return | Description |

| --- | --- | --- |

| `from(string $address, string $name = '')` | `Mailer` | Set the sender address and display name |

| `to(array|string $email, ?string $name = null)` | `Mailer` | Add one or more recipients |

| `cc(array|string $email, ?string $name = null)` | `Mailer` | Add CC recipients |

| `bcc(array|string $email, ?string $name = null)` | `Mailer` | Add BCC recipients |

| `replyTo(array|string $email, ?string $name = null)` | `Mailer` | Set reply-to addresses |

| `setSubject(string $subject)` | `Mailer` | Set the email subject line |

| `setText(string $message)` | `Mailer` | Set the plain-text body |

| `setHTML(string $message)` | `Mailer` | Set the HTML body |

| `setCharset(string $charset)` | `Mailer` | Set character encoding (default: `utf-8`) |

| `setHeader(string $key, string $value)` | `Mailer` | Set a custom MIME header |

| `setProtocol(string $protocol)` | `Mailer` | Set the security protocol and auto-adjust port |

| `useLogin(string $username, string $password)` | `Mailer` | Set SMTP authentication credentials |

| `addAttachment(array|string $attachment, string $name = '')` | `Mailer` | Attach a file (or array of files) |



All composition methods return `$this`, enabling fluent chaining:



```php

$mailer->from('noreply@example.com', 'My App')

       ->to('user@example.com', 'John Doe')

       ->cc('manager@example.com')

       ->setSubject('Monthly Report')

       ->setHTML('<h1>Report</h1><p>See attached.</p>')

       ->addAttachment('/reports/monthly.pdf');

```



## Sending



### send()



Sends the email synchronously (blocking). Opens a TCP socket to the SMTP server, performs the EHLO/STARTTLS handshake, authenticates, and transmits the message. Returns `true` on success.



```php

$success = $mailer->send();

if ($success) {

    echo 'Email sent successfully';

}

```



### sendAsync(ThreadManager $threadManager, ?string $phpBinary = null)



Sends the email in a background process via `ThreadManager`, returning a `Thread` object immediately. The email payload is serialized to a temp file arranged and executed by a runner script — fully non-blocking.



```php

$thread = $mailer->sendAsync($threadManager);

// Continue other work while email sends in background

```



### Mailer::sendPayloadFile(string $payloadPath)



Static method used internally by the async runner. Reconstructs a `Mailer` instance from a JSON payload file and sends the email. Returns `bool`.



## Complete Example



```php

use Razy\Mailer;



$mailer = new Mailer('smtp.example.com', 587);

$mailer->setProtocol(Mailer::SECURE_TLSv12)

       ->useLogin('user@example.com', 'password')

       ->from('noreply@example.com', 'My Application')

       ->to('recipient@example.com', 'Jane Smith')

       ->replyTo('support@example.com')

       ->setSubject('Welcome to Our Platform')

       ->setText('Welcome! Your account is ready.')

       ->setHTML('<h1>Welcome!</h1><p>Your account is ready.</p>')

       ->addAttachment('/docs/welcome-guide.pdf', 'Welcome Guide.pdf');



$success = $mailer->send();



if ($success) {

    echo 'Email delivered!';

} else {

    echo 'Failed to send email.';

}

```



## Async Example



Use `ThreadManager` to send emails in the background without blocking the current request:



```php

use Razy\Mailer;

use Razy\ThreadManager;



$tm = new ThreadManager();



$mailer = new Mailer('smtp.example.com', 587);

$mailer->setProtocol(Mailer::SECURE_TLSv12)

       ->useLogin('user@example.com', 'password')

       ->from('noreply@example.com', 'Notifications')

       ->to('user@example.com')

       ->setSubject('Your order has shipped')

       ->setHTML('<p>Your order #1234 is on the way.</p>');



// Send in background → returns immediately

$thread = $mailer->sendAsync($tm);



// Continue processing the request

echo 'Order confirmation page rendered.';



// Optionally wait for completion

$result = $tm->await($thread->getId());

if ($thread->getExitCode() === 0) {

    echo 'Email sent successfully in background.';

}

```



[[← PreviousSSE|SSE]]

[[Next → SimplifiedMessage|SimplifiedMessage]]

