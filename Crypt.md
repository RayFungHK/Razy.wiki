# Crypt



The `Crypt` class provides simple, symmetric encryption and decryption using AES-256-CBC. It exposes only two static methods — no instantiation required.



## Methods



| Method | Return | Description |

| --- | --- | --- |

| `Crypt::Encrypt(string $text, string $key, bool $toHex = false)` | `string` | Encrypt plaintext with AES-256-CBC |

| `Crypt::Decrypt(string $encryptedText, string $key)` | `string` | Decrypt ciphertext back to plaintext |



## Encrypt



```php

use Razy\Crypt;



$plaintext = 'Sensitive data here';

$key       = 'my-secret-key-32chars-long!!';



// Default: returns base64-encoded string

$encrypted = Crypt::Encrypt($plaintext, $key);



// With $toHex = true: returns URL-safe hex string

$hexEncrypted = Crypt::Encrypt($plaintext, $key, true);

```



When `$toHex` is `true`, the output is a hexadecimal string safe for use in URLs, query parameters, and filenames — no base64 padding characters.



## Decrypt



```php

// Decrypt base64-encoded ciphertext

$decrypted = Crypt::Decrypt($encrypted, $key);

// → "Sensitive data here"



// Decrypt hex-encoded ciphertext

$decrypted = Crypt::Decrypt($hexEncrypted, $key);

// → "Sensitive data here"

```



## Example: Encrypting API Keys



```php

use Razy\Crypt;



$apiKey    = 'sk_live_abc123def456';

$masterKey = 'app-master-encryption-key!!';



// Store encrypted key in database

$stored = Crypt::Encrypt($apiKey, $masterKey);



// Retrieve and decrypt when needed

$originalKey = Crypt::Decrypt($stored, $masterKey);

// → "sk_live_abc123def456"

```



## Example: URL-Safe Tokens



```php

use Razy\Crypt;



// Create a URL-safe encrypted token

$payload = json_encode([

    'user_id'   => 42,

    'expires'   => time() + 3600,

    'scope'     => 'read,write',

]);



$token = Crypt::Encrypt($payload, $key, true);

// Safe for URLs: /verify?token=a1b2c3d4e5f6...



// Verify the token

$data = json_decode(Crypt::Decrypt($token, $key), true);

if ($data['expires'] > time()) {

    // Token is still valid

}

```



## Example: Protecting Sensitive Data



```php

use Razy\Crypt;



// Encrypt before storing in config or database

$dbPassword  = Crypt::Encrypt('db-secret-pass', $masterKey);

$smtpPassword = Crypt::Encrypt('smtp-password', $masterKey);



// Decrypt at runtime

$dsn = 'mysql:host=localhost;dbname=app';

$pdo = new PDO($dsn, 'root', Crypt::Decrypt($dbPassword, $masterKey));

```



[[← PreviousDOM Builder|DOM-Builder]]

[Next →OAuth2](oauth2.html)

