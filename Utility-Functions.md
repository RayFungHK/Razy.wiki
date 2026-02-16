# Utility Functions

Razy provides a set of global helper functions defined in `bootstrap.inc.php` and used throughout the framework. These are available after framework initialisation.

## Path & URL Functions

| Function | Return | Description |
| --- | --- | --- |
| `append(string ...$paths)` | `string` | Join path segments with `/` separator, normalising slashes |
| `tidy(string $path)` | `string` | Normalise path separators and remove trailing slashes |
| `fix_path(string $path)` | `string` | Convert backslashes to forward slashes |
| `relative_path(string $from, string $to)` | `string` | Calculate relative path between two absolute paths |

## String Functions

| Function | Return | Description |
| --- | --- | --- |
| `guid(int $length = 8)` | `string` | Generate a random GUID/token string |
| `format_size(int $bytes)` | `string` | Human-readable file size (KB, MB, GB) |
| `is_cli()` | `bool` | Check if running in CLI mode |

## Array Functions

| Function | Return | Description |
| --- | --- | --- |
| `array_extend(array &$target, array $source)` | `array` | Deep merge source into target (recursive) |
| `array_get(array $array, string $path, mixed $default)` | `mixed` | Get value by dot-path with fallback |
| `array_set(array &$array, string $path, mixed $value)` | `void` | Set value by dot-path (creates intermediate keys) |

## HTTP & Response

| Function | Return | Description |
| --- | --- | --- |
| `header_status(int $code)` | `void` | Send HTTP status code header |
| `redirect(string $url, int $code = 302)` | `void` | HTTP redirect and exit |
| `json_response(mixed $data, int $code = 200)` | `void` | Send JSON response and exit |

## File System

| Function | Return | Description |
| --- | --- | --- |
| `get_files(string $dir, string $ext = '')` | `array` | List files in directory (optionally filtered by extension) |
| `ensure_dir(string $path)` | `bool` | Create directory recursively if not exists |
| `copy_dir(string $src, string $dest)` | `bool` | Recursively copy directory |

## Usage Example

```php
// Path joining
$path = append('/var/www', 'modules', 'demo');
// → "/var/www/modules/demo"

// Generate unique ID
$id = guid(16);
// → "a1b2c3d4e5f6g7h8"

// Deep array merge
$config = ['db' => ['host' => 'localhost']];
array_extend($config, ['db' => ['port' => 3306]]);
// → ['db' => ['host' => 'localhost', 'port' => 3306]]

// Dot-path access
$host = array_get($config, 'db.host', '127.0.0.1');

// File size formatting
echo format_size(1048576); // "1.00 MB"
```

[[API-Reference|← PreviousAPI Reference]]
[[Simple-Syntax|Next →Simple Syntax]]
