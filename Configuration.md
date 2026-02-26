# Configuration



The `Configuration` class extends `Collection` (which extends PHP's `ArrayObject`), adding file-backed persistence with automatic format detection. Load a config file once and access, modify, or save it using familiar array syntax and Collection query features.



## Inheritance Chain



```

ArrayObject

  →? Razy\Collection

       →? Razy\Configuration

```



Because `Configuration` extends `Collection`, every method available on Collection — selector queries, array access, iteration, counting, serialization — works identically on a Configuration instance.



## Constructor



```php

use Razy\Configuration;



// Auto-detects format from file extension

$config = new Configuration('/path/to/config.json');

$config = new Configuration('/path/to/settings.yaml');

$config = new Configuration('/path/to/app.ini');

$config = new Configuration('/path/to/database.php');

```



The constructor accepts a single `string $path` argument. The file extension determines the parser:



## Supported Formats



| Extension | Format | Notes |

| --- | --- | --- |

| `.php` | PHP array | File must return an array |

| `.json` | JSON | Standard JSON object/array |

| `.ini` | INI | Parsed with sections support |

| `.yaml` / `.yml` | YAML | Uses Razy's built-in YAML parser |



### PHP Format



```

// config/database.php

return [

    'driver'   => 'mysql',

    'host'     => '127.0.0.1',

    'port'     => 3306,

    'database' => 'myapp',

    'username' => 'root',

    'password' => 'secret',

];

```



### JSON Format



```

// config/app.json

{

    "name": "MyApp",

    "debug": true,

    "version": "1.0.0"

}

```



### YAML Format



```bash

# config/routes.yaml

name: MyApp

debug: true

database:

  driver: mysql

  host: 127.0.0.1

```



### INI Format



```

; config/settings.ini

[general]

app_name = MyApp

debug = true



[database]

driver = mysql

host = 127.0.0.1

```



## Accessing Values



```php

$config = new Configuration('config/database.php');



// Array access (inherited from ArrayObject)

$driver = $config['driver'];      // "mysql"

$host   = $config['host'];        // "127.0.0.1"



// Collection selector query

$port = $config('port');          // 3306



// Iteration

foreach ($config as $key => $value) {

    echo "$key: $value";

}

```



## Modifying & Saving



```php

// Modify values

$config['host'] = '192.168.1.100';

$config['port'] = 3307;



// Save back to the same file

$config->save();

```



The `save()` method writes the current data back to the original file path in its detected format. It returns the `Configuration` instance for chaining.



## Methods



| Method | Return | Description |

| --- | --- | --- |

| `__construct(string $path)` | — | Load config file; format auto-detected from extension |

| `save()` | `Configuration` | Save current data back to the file |



All other methods are inherited from `Collection` and `ArrayObject` → see the [[Collection|Collection]] documentation for the full API.



## Practical Example



```php

use Razy\Configuration;



// Load application settings

$settings = new Configuration('config/app.json');



// Read nested values via Collection selectors

$dbHost = $settings('database.host');



// Toggle debug mode and save

$settings['debug'] = false;

$settings->save();



// Convert to plain array for passing to other systems

$array = $settings->array();

```



[[← PreviousCollection|Collection]]

[[Next → HashMap|HashMap]]

