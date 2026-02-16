# Sites Configuration

Razy maps incoming HTTP requests to distributors through a layered configuration system. The framework reads domain and path mappings from `sites.inc.php`, applies global settings from `config.inc.php`, and loads module sets defined in each distributor's `dist.php`.

## Overview

When a request arrives, Razy resolves the target distributor using a three-step process:

1. **Domain matching** — The request domain is looked up in `sites.inc.php` (with alias support).
2. **Path matching** — The URL path is matched against registered path prefixes for that domain.
3. **Distributor loading** — The matched distributor code is used to locate and load the corresponding `dist.php`, which declares which modules to boot.

## sites.inc.php

The main domain-to-distributor mapping file, located at the project root. It returns an associative array with `domains` and optional `alias` keys:

```
return [
    'domains' => [
        'localhost' => [
            '/' => 'testsite',          // Root path → testsite distributor
            '/appdemo' => 'appdemo',    // Sub-path → appdemo distributor
        ],
        'example.com' => [
            '/' => 'production',
            '/api' => 'api-server',
        ],
    ],
    'alias' => [
        'www.example.com' => 'example.com',   // Domain alias
    ],
];
```

Each domain maps URL path prefixes to distributor codes. The longest matching prefix wins. Aliases redirect one domain to another's configuration without duplication.

## config.inc.php

Global framework configuration, also at the project root:

```
return [
    'debug' => false,
    'phar_location' => '/path/to/razy',
    'timezone' => 'UTC',
];
```

| Key | Type | Description |
| --- | --- | --- |
| `debug` | `bool` | Enable debug mode (verbose errors, stack traces) |
| `phar_location` | `string` | Absolute path to the Razy PHAR file or source directory |
| `timezone` | `string` | Default timezone for the framework |

## dist.php

The distributor configuration file — the most important config in any Razy project. Located inside the distributor's directory (e.g., `sites/testsite/dist.php`), it defines which modules to load and how:

```
return [
    'dist' => 'mysite',
    'modules' => [
        '*' => [                           // Default tag (wildcard)
            'vendor/module-a' => '*',      // Latest version
            'vendor/module-b' => 'default', // Default version
            'vendor/module-c' => '1.0.0',  // Specific version
        ],
        'v2' => [                          // Tagged version
            'vendor/module-a' => '2.0.0',
        ],
    ],
    'global_module' => false,             // Allow global shared modules
    'autoload_shared' => false,           // Auto-load shared modules
    'greedy' => true,                     // Load all modules in folder
    'strict' => false,                    // Strict mode
    'internal_bridge' => [                 // Cross-distributor bridge
        'enabled' => true,
        'allow' => ['siteB' => true],
        'secret' => 'bridge-secret',
        'path' => '/__internal/bridge',
    ],
];
```

| Key | Type | Description |
| --- | --- | --- |
| `dist` | `string` | Unique distributor code identifier |
| `modules` | `array` | Tag-to-module version mapping table |
| `global_module` | `bool` | Whether to allow loading modules from the global shared folder |
| `autoload_shared` | `bool` | Automatically load all shared modules |
| `greedy` | `bool` | Load all modules found in the modules folder |
| `strict` | `bool` | Strict mode — fail on missing modules |
| `internal_bridge` | `array` | Cross-distributor communication bridge settings |

## Dist Tagging

Tags allow switching module version sets per-environment. In `sites.inc.php`, a distributor code can include a tag suffix using `@`:

```
// sites.inc.php
'localhost' => [
    '/' => 'mysite@v2',   // Use the 'v2' tag
],
```

The `modules` table in `dist.php` maps tags to version sets. The `*` tag is the default/wildcard — it is used when no tag is specified or as a fallback. When a tag is specified:

1. Razy loads the `*` (default) tag first as the base set.
2. The specified tag's entries override or supplement the defaults.

This enables switching between development and production module versions without changing distributor code.

## CLI Management

Use the Razy CLI to manage site mappings without editing files manually:

```bash
# Add or update a site mapping
php Razy.phar set localhost / testsite

# Remove a site mapping
php Razy.phar remove localhost /

# Create a domain alias
php Razy.phar link www.example.com example.com

# Remove a domain alias
php Razy.phar unlink www.example.com
```

Each command updates `sites.inc.php` automatically and regenerates rewrite rules if applicable.

## Rewrite Rules

After modifying site mappings, regenerate the `.htaccess` file to match your configuration:

```bash
php Razy.phar rewrite
```

This command reads the current `sites.inc.php` and rebuilds `.htaccess` with the correct rewrite rules for each domain and path mapping. Always run this after adding, removing, or modifying site entries to keep the web server routing in sync.

[[Simple-Syntax|← PreviousSimple Syntax]]
[[Packaging-Distribution|Next →Packaging & Distribution]]
