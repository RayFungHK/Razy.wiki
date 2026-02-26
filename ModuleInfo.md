# ModuleInfo

`ModuleInfo` is a read-only metadata object describing a loaded module. It is obtained via `$this->module` inside a Controller and is not instantiated directly — the framework creates it automatically when a module is loaded.

## Module Code Format

Every module code must follow the vendor/package naming convention and match the regex pattern:

```php
^[a-z0-9]([_.-]?[a-z0-9]+)*(\/[a-z0-9](([_.]?|-{0,2})[a-z0-9]+)*)+$
```

Examples of valid module codes:

```
'vendor/my-module'
'razy/core'
'my-org/auth.service'
```

## Methods

| Method | Return | Description |
| --- | --- | --- |
| `getCode()` | `string` | Full module code in vendor/package format |
| `getClassName()` | `string` | Class name (last segment of the module code) |
| `getPath(bool $relative = false)` | `string` | Module directory path (absolute or relative) |
| `getVersion()` | `string` | Module version string |
| `getAuthor()` | `string` | Author name |
| `getDescription()` | `string` | Module description |
| `getAlias()` | `string` | Module alias (defaults to the class name if not set) |
| `getAPIName()` | `string` | API name used for cross-module communication |
| `getPrerequisite()` | `array` | Required packages as `[package => version]` |
| `getRequire()` | `array` | Required modules as `[code => version]` |
| `getAssets()` | `array` | Asset mapping array |
| `getMetadata(ModuleInfo $requesterInfo, ?string $key = null)` | `mixed` | Metadata for a specific requester module |
| `isShared()` | `bool` | Whether the module is shared across sites |
| `isPharArchive()` | `bool` | Whether the module is loaded from app.phar |
| `isShadowAsset()` | `bool` | Whether shadow asset mode is enabled |
| `getContainerPath(bool $isRelative = false)` | `string` | Container directory path (absolute or relative) |

## Usage Example

Access module metadata inside a Controller's `__onInit` method:

```php
class Controller extends Razy\Controller
{
    public function __onInit(): void
    {
        // Access the ModuleInfo object
        $module = $this->module;

        // Get module identity
        $code    = $module->getCode();        // 'vendor/my-module'
        $class   = $module->getClassName();   // 'my-module'
        $version = $module->getVersion();    // '1.0.0'
        $author  = $module->getAuthor();     // 'Author'

        // Get paths
        $absPath = $module->getPath();            // '/var/www/sites/mysite/vendor/my-module'
        $relPath = $module->getPath(true);       // 'sites/mysite/vendor/my-module'

        // Check module properties
        if ($module->isShared()) {
            // Shared module logic
        }

        // Get API name for cross-module calls
        $api = $module->getAPIName(); // 'mymod'
    }
}
```

## package.php Format

The `package.php` file in the module root defines the configuration that `ModuleInfo` reads. It must return an associative array:

```
return [
    'module_code'  => 'vendor/my-module',
    'name'         => 'My Module',
    'author'       => 'Author',
    'description'  => 'Description',
    'version'      => '1.0.0',
    'api_name'     => 'mymod',
    'require'      => [
        'vendor/other' => '>=1.0.0',
    ],
];
```

[[← PreviousAPI Reference|API-Reference]]
[[Next → Utility Functions|Utility-Functions]]
