# Collection



The `Collection` class extends PHP's `ArrayObject` with CSS-like selector queries, a chainable `Processor` pipeline, deep array conversion, and an extensible plugin system via `PluginTrait`.



## Creating a Collection



```php

use Razy\Collection;



$data = new Collection([

    'users' => [

        ['name' => 'Alice', 'role' => 'admin', 'age' => 30],

        ['name' => 'Bob',   'role' => 'user',  'age' => 25],

        ['name' => 'Carol', 'role' => 'admin', 'age' => 28],

    ],

    'meta' => ['count' => 3],

]);

```



You can also create a Collection from the static factory method:



```php

use Razy\ArrayUtil;



$data = ArrayUtil::collect(['key' => 'value']);

```



## Selector Syntax



Use the invocable `$collection($selector)` to query with a CSS-like selector string. This returns a `Processor` object:



```php

// Dot-path traversal

$processor = $data('users.0.name');      // → "Alice"



// Wildcard → matches all children at that level

$names = $data('users.*.name');          // → ["Alice", "Bob", "Carol"]



// Comma-separated multiple selectors (results merged)

$result = $data('users.*.name, meta.count');



// Quoted keys for special characters or spaces

$result = $data("'key with spaces'.child");



// Inline filter chains

$filtered = $data('users.*:istype(array)');

```



### Selector Reference



| Pattern | Description |

| --- | --- |

| `key1.key2.key3` | Dot-separated path traversal |

| `*` | Wildcard — matches all children at the current level |

| `:filterName(args)` | Apply a filter plugin inline |

| `path1, path2` | Multiple selectors (merged results) |

| `'key with spaces'` | Quoted keys for keys containing dots or special characters |



## Core Methods



| Method | Return | Description |

| --- | --- | --- |

| `__invoke(string $filter)` | `Processor` | Query using selector syntax |

| `array()` | `array` | Deep-convert to a native PHP array (recursively unwraps nested Collections) |

| `loadPlugin(string $type, string $name)` | `Closure\|null` | Load a named plugin by type and name |

| `&offsetGet(mixed $key)` | `mixed` | Returns values by reference for in-place modification |

| `__serialize()` | `array` | Custom serialization (stores internal array) |

| `__unserialize(array $data)` | `void` | Custom unserialization (restores from array) |



## Processor Class



The `Processor` is returned by the selector query and provides chainable operations on matched data.



### How It Works



- Calling any method via `__call()` modifies the **original** Collection data in place and returns `$this` for chaining.

- Use `get()` to obtain a **new** Collection copy of the current matched data.

- Use `getArray()` to obtain a plain PHP array of the current matched data.



```php

// Chain processor plugins → modifies original data

$data('users.*.age')->int();



// Get a new Collection from matched data

$ageCollection = $data('users.*.age')->get();



// Get a plain array from matched data

$ages = $data('users.*.age')->getArray();

```



### Processor API



| Method | Return | Description |

| --- | --- | --- |

| `__call(string $method, array $args)` | `Processor` | Invokes a processor plugin on matched data (chainable, modifies original) |

| `get()` | `Collection` | Returns a new Collection containing the currently matched data |

| `getArray()` | `array` | Returns a plain PHP array of the currently matched data |



### Chaining Example



```php

// Trim all user names, then convert ages to integers

$data('users.*.name')->trim();

$data('users.*.age')->int();



// Chain multiple processors

$data('users.*.name')->trim()->get();

```



## Built-in Plugins



Collection ships with several built-in filter and processor plugins:



### Filter Plugins



Filters are used in selectors to narrow down matched elements:



| Plugin | Usage | Description |

| --- | --- | --- |

| `istype` | `:istype(string)` | Keep only values matching the given PHP type (`string`, `array`, `int`, etc.) |



### Processor Plugins



Processors transform matched values via the `Processor` chain:



| Plugin | Usage | Description |

| --- | --- | --- |

| `int` | `->int()` | Cast matched values to integer |

| `float` | `->float()` | Cast matched values to float |

| `trim` | `->trim()` | Trim whitespace from matched string values |



## Custom Plugins



Create custom plugins by adding PHP files to a plugin folder. Plugin files follow the naming convention `{type}.{name}.php` and return a `Closure`.



### Plugin Types



- **`filter`** — Decides whether a value is included in the result set. Receives the value and any arguments from the selector.

- **`processor`** — Transforms a value. Receives the value and any arguments from the processor call.



### Creating a Filter Plugin



```php

// plugins/filter.admin_only.php

return function (mixed $value): bool {

    return is_array($value) && ($value['role'] ?? '') === 'admin';

};



// Usage in selector

$admins = $data('users.*:admin_only');

```



### Creating a Processor Plugin



```php

// plugins/processor.uppercase.php

return function (mixed $value): mixed {

    return is_string($value) ? strtoupper($value) : $value;

};



// Usage via Processor chain

$data('users.*.name')->uppercase();

```



### Registering Plugin Folders



```php

Collection::addPluginFolder('/path/to/plugins');

```



## Array Access



Collection implements `ArrayAccess`, `Countable`, and `IteratorAggregate` through `ArrayObject`:



```php

// Standard array access

$data['users'][0]['name']; // "Alice"



// Countable

count($data); // 2 (users, meta)



// Iterable

foreach ($data as $key => $value) { ... }



// Serialization

$serialized = serialize($data);

$restored = unserialize($serialized);

```



## Worker Mode Support



In FrankenPHP worker mode, call `resetPlugins()` to clear cached plugin closures between requests, preventing stale state:



```php

Collection::resetPlugins();

```



## Practical Patterns



### Nested Data Extraction



```php

$config = new Collection([

    'database' => [

        'connections' => [

            'mysql' => ['host' => 'localhost', 'port' => 3306],

            'redis' => ['host' => '127.0.0.1', 'port' => 6379],

        ],

    ],

]);



// Extract all connection hosts

$hosts = $config('database.connections.*.host')->getArray();

// ['localhost', '127.0.0.1']

```



### Inline Type Casting



```php

$form = new Collection(['age' => '25', 'score' => '98.5', 'name' => '  Alice  ']);



$form('age')->int();

$form('score')->float();

$form('name')->trim();



$form->array();

// ['age' => 25, 'score' => 98.5, 'name' => 'Alice']

```



[[← PreviousDatabase|Database]]

[[Next → Template Engine|Template-Engine]]

