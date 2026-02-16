# Collection

The `Collection` class extends PHP's `ArrayObject` with chainable filtering, CSS-like selector queries, and deep array conversion. It also supports plugins via `PluginTrait`.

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

## Selector Syntax

Use the invocable `$collection($selector)` to query with a CSS-like selector that returns a `Processor` object:

```php
// Dot-path access
$processor = $data('users.0.name');  // → "Alice"

// Wildcard
$names = $data('users.*.name');     // → ["Alice", "Bob", "Carol"]

// Multiple selectors
$result = $data('users.*.name, meta.count');

// Filters
$admins = $data('users.*:filterName(param1, param2)');
```

## Selector Reference

| Pattern | Description |
| --- | --- |
| `key1.key2.key3` | Dot-separated path traversal |
| `*` | Wildcard — matches all children |
| `:filterName(args)` | Apply a filter plugin |
| `path1, path2` | Multiple selectors (merged results) |
| `'key with spaces'` | Quoted keys for special chars |

## Core Methods

| Method | Return | Description |
| --- | --- | --- |
| `__invoke(string $filter)` | `Processor` | Query with selector syntax |
| `array()` | `array` | Deep-convert to native array |
| `loadPlugin(string $type, string $name)` | `Closure|null` | Load a filter plugin |
| `offsetGet(mixed $key)` | `mixed` | Reference-returning array access |

## Processor Class

Returned by the selector query, `Processor` provides chainable operations on matched data:

```php
$result = $data('users.*.name')
    ->sort()
    ->unique()
    ->toArray();
```

## Array Access

Collection implements `ArrayAccess`, `Countable`, `IteratorAggregate`, and `Serializable` through `ArrayObject`:

```php
// Standard array access
$data['users'][0]['name']; // "Alice"

// Countable
count($data); // 2 (users, meta)

// Iterable
foreach ($data as $key => $value) { ... }

// Serialize/unserialize
$serialized = serialize($data);
```

## Filter Plugins

Custom filter plugins can be loaded from a `filter/` directory using `PluginTrait`. Filters are invoked via the selector syntax:

```php
// filter/greaterThan.php
return function($value, $threshold) {
    return $value > (int)$threshold;
};

// Usage
$seniors = $data('users.*:greaterThan(age, 28)');
```

[[Database|← PreviousDatabase]]
[[Template-Engine|Next →Template Engine]]
