# Authenticator (TOTP/HOTP)



Razy includes a built-in **two-factor authentication** system implementing RFC 6238 (TOTP) and RFC 4226 (HOTP). The `Authenticator` class provides static methods for generating secrets, computing codes, verifying codes, and generating provisioning URIs for authenticator apps (Google Authenticator, Authy, etc.).



---



## Table of Contents



- [Quick Start](#quick-start)

- [Generating Secrets](#generating-secrets)

- [TOTP (Time-Based)](#totp-time-based)

- [HOTP (Counter-Based)](#hotp-counter-based)

- [Provisioning URIs & QR Codes](#provisioning-uris--qr-codes)

- [Backup Codes](#backup-codes)

- [Base32 Encoding](#base32-encoding)

- [Configuration](#configuration)

- [API Reference](#api-reference)



---



## Quick Start



```php

use Razy\Authenticator;



// Generate a secret for the user

$secret = Authenticator::generateSecret();

// e.g. 'JBSWY3DPEHPK3PXP4ZQXMZLSMF'



// Generate provisioning URI for authenticator app

$uri = Authenticator::getProvisioningUri(

    secret: $secret,

    account: 'john@example.com',

    issuer: 'MyApp'

);



// User scans QR code and enters the 6-digit code

$isValid = Authenticator::verifyCode($secret, '123456');

```



---



## Generating Secrets



```php

use Razy\Authenticator;



// Default: 20 bytes → 32 Base32 characters

$secret = Authenticator::generateSecret();



// Custom length (minimum 16 bytes)

$secret = Authenticator::generateSecret(length: 32);



// The secret should be stored securely per user

// Store: $user->totp_secret = $secret;

```



---



## TOTP (Time-Based)



TOTP generates a code based on the current time. Codes rotate every 30 seconds by default.



### Getting the Current Code



```php

// Current code (6 digits, 30-second period, sha1)

$code = Authenticator::getCode($secret);

// e.g. '482915'



// Custom parameters

$code = Authenticator::getCode(

    secret: $secret,

    digits: 6,

    period: 30,

    algorithm: 'sha1',

    timestamp: null     // null = current time

);



// Code at a specific timestamp (for testing)

$code = Authenticator::getCode($secret, timestamp: 1700000000);

```



### Verifying a Code



```php

// Verify with time window tolerance (±1 period by default)

$valid = Authenticator::verifyCode($secret, '482915');



// Custom window (check ±2 periods = 5 total codes)

$valid = Authenticator::verifyCode(

    secret: $secret,

    code: '482915',

    digits: 6,

    period: 30,

    algorithm: 'sha1',

    window: 2,           // check codes from t-2 to t+2

    timestamp: null

);

```



> **Security:** `verifyCode()` uses `hash_equals()` for timing-safe comparison.



### Time Window



The `window` parameter defines how many periods before/after the current time to check:



```

window = 0: only current period

window = 1: current ± 1 (3 codes total, ±30 seconds)

window = 2: current ± 2 (5 codes total, ±60 seconds)

```



---



## HOTP (Counter-Based)



HOTP generates a code based on a counter value. The counter must be incremented after each successful verification.



### Getting a Code



```php

// Code for counter value

$code = Authenticator::getHotpCode(

    secret: $secret,

    counter: 0,

    digits: 6,

    algorithm: 'sha1'

);

```



### Verifying a Code



```php

// Verify and get the matched counter

$matchedCounter = Authenticator::verifyHotpCode(

    secret: $secret,

    code: '482915',

    counter: 5,          // expected counter

    digits: 6,

    algorithm: 'sha1',

    window: 5            // look-ahead window (check counters 5-10)

);



if ($matchedCounter !== false) {

    // Store counter + 1 for next verification

    $user->hotp_counter = $matchedCounter + 1;

}

```



> **Important:** `verifyHotpCode()` returns the matched counter value (int) on success, or `false` on failure. Always store `$matchedCounter + 1` as the new counter.



---



## Provisioning URIs & QR Codes



Generate URIs for authenticator apps to scan:



### TOTP URI



```php

$uri = Authenticator::getProvisioningUri(

    secret: $secret,

    account: 'john@example.com',

    issuer: 'MyApp',

    digits: 6,

    period: 30,

    algorithm: 'sha1'

);

// otpauth://totp/MyApp:john%40example.com?secret=JBSWY3DP...&issuer=MyApp&algorithm=SHA1&digits=6&period=30

```



### HOTP URI



```php

$uri = Authenticator::getHotpProvisioningUri(

    secret: $secret,

    account: 'john@example.com',

    issuer: 'MyApp',

    counter: 0,

    digits: 6,

    algorithm: 'sha1'

);

// otpauth://hotp/MyApp:john%40example.com?secret=JBSWY3DP...&issuer=MyApp&counter=0&algorithm=SHA1&digits=6

```



### QR Code



Generate a QR code data URI (via Google Chart API):



```php

$dataUri = Authenticator::getQrCodeDataUri(

    uri: $uri,

    size: 200,

    fgColor: '#000000',

    bgColor: '#ffffff'

);



// Use in HTML

echo "<img src=\"{$dataUri}\" alt=\"Scan with authenticator app\">";

```



---



## Backup Codes



Generate one-time backup codes for account recovery:



```php

$codes = Authenticator::generateBackupCodes(

    count: 8,     // number of codes

    length: 8     // characters per code

);

// ['a1b2c3d4', 'e5f6g7h8', ...]



// Store hashed codes in database

foreach ($codes as $code) {

    $hashed = password_hash($code, PASSWORD_BCRYPT);

    // save $hashed

}



// Show plain codes to user ONCE → they must save them

```



---



## Base32 Encoding



Utility methods for Base32 encoding/decoding (RFC 4648):



```php

$encoded = Authenticator::base32Encode('Hello');   // 'JBSWY3DP'

$decoded = Authenticator::base32Decode('JBSWY3DP'); // 'Hello'

```



---



## Configuration



### Supported Algorithms



| Algorithm | Constant |

| --- | --- |

| SHA-1 | `'sha1'` (default) |

| SHA-256 | `'sha256'` |

| SHA-512 | `'sha512'` |



### Default Constants



| Constant | Value |

| --- | --- |

| `DEFAULT_DIGITS` | `6` |

| `DEFAULT_PERIOD` | `30` seconds |

| `DEFAULT_WINDOW` | `1` |

| `DEFAULT_ALGORITHM` | `'sha1'` |

| `DEFAULT_SECRET_LENGTH` | `20` bytes |

| `BASE32_ALPHABET` | `'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567'` |



---



## API Reference



| Method | Signature | Description |

| --- | --- | --- |

| `generateSecret` | `(int $length = 20): string` | Generate Base32 secret (min 16 bytes) |

| `generateBackupCodes` | `(int $count = 8, int $length = 8): array` | Generate recovery codes |

| `getCode` | `(string $secret, int $digits = 6, int $period = 30, string $algorithm = 'sha1', ?int $timestamp = null): string` | TOTP code |

| `getHotpCode` | `(string $secret, int $counter, int $digits = 6, string $algorithm = 'sha1'): string` | HOTP code |

| `verifyCode` | `(string $secret, string $code, int $digits = 6, int $period = 30, string $algorithm = 'sha1', int $window = 1, ?int $timestamp = null): bool` | Verify TOTP |

| `verifyHotpCode` | `(string $secret, string $code, int $counter, int $digits = 6, string $algorithm = 'sha1', int $window = 5): int\|false` | Verify HOTP (returns counter) |

| `getProvisioningUri` | `(string $secret, string $account, string $issuer, int $digits = 6, int $period = 30, string $algorithm = 'sha1'): string` | TOTP URI |

| `getHotpProvisioningUri` | `(string $secret, string $account, string $issuer, int $counter = 0, int $digits = 6, string $algorithm = 'sha1'): string` | HOTP URI |

| `getQrCodeDataUri` | `(string $uri, int $size = 200, string $fgColor = '#000000', string $bgColor = '#ffffff'): string` | QR data URI |

| `base32Encode` | `(string $data): string` | Base32 encode |

| `base32Decode` | `(string $encoded): string` | Base32 decode |



[[← Previous: Env|Env]]

[[AuthManager|Next: AuthManager →]]

