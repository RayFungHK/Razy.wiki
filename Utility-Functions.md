# Utility Functions



Razy provides utility functions through two mechanisms: **Util classes** (recommended) and **legacy global helper functions** (deprecated). The Util classes are the canonical API; the global helpers remain for backward compatibility.



## Util Classes (Recommended)



All utility functions are organized into static-method classes under `Razy\Util\`:



| Class | Methods | Purpose |

| --- | --- | --- |

| `ArrayUtil` | `construct()`, `refactor()`, `compare()`, `wrap()` | Array manipulation |

| `DateUtil` | `getFutureWeekday()`, `getWeekdayDiff()`, `getDayDiff()` | Date calculations |

| `NetworkUtil` | `is_fqdn()`, `format_fqdn()`, `isSSL()`, `getIP()`, `isIPInRange()` | Network utilities |

| `PathUtil` | `tidy()`, `append()`, `resolve()`, `fixTraversal()`, `isDirectory()` | Path manipulation |

| `StringUtil` | `guid()`, `isJSON()`, `formatFileSize()`, `sortByPathLevel()` | String utilities |

| `VersionUtil` | `versionStandardize()`, `versionCompare()` | Semantic version comparison |



### PathUtil & StringUtil



```php

use Razy\Util\PathUtil;

use Razy\Util\StringUtil;



// Path joining

$path = PathUtil::append('/var/www', 'sites', 'mysite');

// → "/var/www/sites/mysite"



// Path normalization → removes duplicate slashes, preserves protocol

$clean = PathUtil::tidy('path//to\\file/');

// → "path/to/file"



// Resolve traversals (.. and .)

$resolved = PathUtil::fixPath('/var/www/../data/./cache');

// → "/data/cache"



// Check if path ends with separator

PathUtil::isDirPath('/var/www/');  // → true

PathUtil::isDirPath('/var/www');   // → false



// Generate GUID (4-char clips separated by dashes)

$id = StringUtil::guid(4);

// → "a1b2-c3d4-e5f6-g7h8"



// Validate JSON string

StringUtil::isJson('{"key":"value"}');  // → true

StringUtil::isJson('not json');          // → false



// Format file sizes

echo StringUtil::getFilesizeString(1536);       // → "1.50kb"

echo StringUtil::getFilesizeString(2048, 0);    // → "2kb"

```



### VersionUtil



```php

use Razy\Util\VersionUtil;



// Standardize to 4-segment format

VersionUtil::standardize('1.2');     // → "1.2.0.0"

VersionUtil::standardize('1.0.0');   // → "1.0.0.0"



// Compare versions against constraints

VersionUtil::vc('>=1.0.0', '1.2.3');       // → true

VersionUtil::vc('<2.0', '1.5.0');          // → true

VersionUtil::vc('1.0 - 2.0', '1.5.0');    // → true   (range)

VersionUtil::vc('^1.2', '1.9.0');          // → true   (caret → same major)

VersionUtil::vc('~1.2', '1.2.5');          // → true   (tilde → same major.minor)

VersionUtil::vc('1.0.* || 2.0.*', '2.0.1'); // → true (logical OR)

```



### ArrayUtil



```php

use Razy\Util\ArrayUtil;



// Merge arrays following a structure template

$template = ['name' => '', 'role' => 'user', 'active' => true];

$input    = ['name' => 'Alice', 'extra' => 'ignored'];

$result   = ArrayUtil::construct($template, $input);

// → ['name' => 'Alice', 'role' => 'user', 'active' => true]



// Refactor → extract specific keys from associated data

$users = [

    ['id' => 1, 'name' => 'Alice', 'email' => 'alice@example.com'],

    ['id' => 2, 'name' => 'Bob',   'email' => 'bob@example.com'],

];

$names = ArrayUtil::refactor($users, 'name');

// → ['Alice', 'Bob']



// Compare values with operators

ArrayUtil::comparison(10, 5, '>');           // → true

ArrayUtil::comparison('hello', 'he', '^=');  // → true (starts with)

ArrayUtil::comparison('world', 'rl', '*=');  // → true (contains)

ArrayUtil::comparison('test', 'st', '$=');   // → true (ends with)

ArrayUtil::comparison('a', ['a', 'b'], '|='); // → true (in array)



// Convert data to Collection

$collection = ArrayUtil::collect(['key' => 'value']);

```



### DateUtil



```php

use Razy\Util\DateUtil;



// Get the date N business days from a start date (skips weekends)

$futureDate = DateUtil::getFutureWeekday('2025-01-06', 5);

// → "2025-01-13" (skips Sat/Sun)



// With holidays excluded

$holidays   = ['2025-01-09', '2025-01-10'];

$futureDate = DateUtil::getFutureWeekday('2025-01-06', 5, $holidays);

// → "2025-01-15" (skips weekends + holidays)



// Weekday difference between two dates

$diff = DateUtil::getWeekdayDiff('2025-01-06', '2025-01-17');

// → 9 (excludes Sat/Sun)



// Calendar day difference

$days = DateUtil::getDayDiff('2025-01-01', '2025-01-31');

// → 30

```



### NetworkUtil



```php

use Razy\Util\NetworkUtil;



// Validate FQDN

NetworkUtil::isFqdn('example.com');        // → true

NetworkUtil::isFqdn('localhost');           // → false

NetworkUtil::isFqdn('example.com:8080', true); // → true (with port)



// Format FQDN → trim and remove leading dots

NetworkUtil::formatFqdn('  .example.com ');

// → "example.com"



// Detect SSL (reads server headers)

$isSecure = NetworkUtil::isSsl();



// Get visitor IP address

$ip = NetworkUtil::getIP();



// Check if IP is within a CIDR range

NetworkUtil::ipInRange('192.168.1.50', '192.168.1.0/24');  // → true

NetworkUtil::ipInRange('10.0.0.1', '192.168.1.0/24');      // → false

```



## Legacy Global Functions (Deprecated)



> **⚠️ Warning:** The following global helper functions in the `Razy\` namespace are **deprecated** as of v0.5.x. They are thin wrappers around the Util classes and will be removed in v2.0. Use the Util class methods directly instead.



| Deprecated Function | Replacement |

| --- | --- |

| `Razy\append()` | `PathUtil::append()` |

| `Razy\tidy()` | `PathUtil::tidy()` |

| `Razy\fix_path()` | `PathUtil::tidy()` |

| `Razy\guid()` | `StringUtil::guid()` |

| `Razy\format_size()` | `StringUtil::formatFileSize()` |

| `Razy\is_fqdn()` | `NetworkUtil::is_fqdn()` |

| `Razy\format_fqdn()` | `NetworkUtil::format_fqdn()` |



[[← PreviousAPI Reference|API-Reference]]

[[Next → Simple Syntax|Simple-Syntax]]

