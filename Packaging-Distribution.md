# Packaging & Distribution

Razy provides a complete packaging system for versioning, archiving, and distributing modules. Each module declares its metadata in `module.php`, defines per-version configuration in `package.php`, and can be packed into distributable PHAR archives.

## Overview

The packaging workflow follows these steps:

1. **Define metadata** — Create `module.php` at the module root with module code, name, and version.
2. **Configure versions** — Each version folder contains a `package.php` with dependencies and API settings.
3. **Pack** — Use the CLI to create a `.phar` archive for distribution.
4. **Publish** — Push packed modules to a GitHub-based repository (see [[Repository-Publishing|Repository & Publishing]]).

## module.php

The module metadata file sits at the module root directory (NOT inside a version folder). It declares the module's identity:

```
return [
    'module_code' => 'vendor/my-module',
    'name' => 'My Module',
    'author' => 'Author Name',
    'description' => 'Module description',
    'version' => '1.0.0',
];
```

| Key | Type | Description |
| --- | --- | --- |
| `module_code` | `string` | Unique identifier in `vendor/name` format |
| `name` | `string` | Human-readable module name |
| `author` | `string` | Author or organization name |
| `description` | `string` | Brief module description |
| `version` | `string` | Current module version (semver) |

## package.php

Each version folder (e.g., `default/`, `1.0.0/`) contains a `package.php` that defines what gets loaded for that version:

```
return [
    'module_code' => 'vendor/my-module',
    'author' => 'Author Name',
    'description' => 'My Module package',
    'version' => '1.0.0',
    'api_name' => 'mymod',
    'require' => [
        'vendor/other-module' => '>=1.0.0',
    ],
];
```

| Key | Type | Description |
| --- | --- | --- |
| `module_code` | `string` | Must match the parent `module.php` |
| `author` | `string` | Author name for this version |
| `description` | `string` | Version-specific description |
| `version` | `string` | Version string for this package |
| `api_name` | `string` | Cross-module API name (used by other modules to call this module) |
| `require` | `array` | Dependencies — module codes mapped to version constraints |

## Version Management

A module's directory structure supports multiple versions side-by-side:

```
modules/vendor/my-module/
├── module.php           // Module-level metadata
├── default/             // Default version
│   ├── package.php
│   ├── controller/
│   └── view/
└── 1.0.0/               // Tagged version
    ├── package.php
    └── controller/
```

Each version folder is self-contained with its own `package.php`, controllers, views, and assets. The framework selects the correct version based on the distributor's tag configuration.

## Dist Tagging Revisited

The `modules` table in `dist.php` maps tags to version sets. This determines which version folder is loaded for each module:

```
'modules' => [
    '*' => [
        'vendor/module-a' => '*',       // '*' version → loads latest available
        'vendor/module-b' => 'default', // 'default' → loads default/ folder
    ],
    'v2' => [
        'vendor/module-a' => '2.0.0',   // Specific version → loads 2.0.0/ folder
    ],
],
```

When the distributor is loaded with `mysite@v2`, module-a resolves to the `2.0.0/` folder, while module-b falls back to `default/` from the wildcard tag.

## Module Package Version

Version strings in the modules table support several conventions:

| Version String | Meaning |
| --- | --- |
| `default` | Load the `default/` version folder |
| `*` | Load the latest available version |
| `1.0.0` | Load the exact `1.0.0/` version folder |
| `>=1.0.0` | Load the latest version that satisfies the constraint (used in `require`) |

## Packing Modules

Use the CLI to create a distributable `.phar` archive from a module:

```bash
php Razy.phar pack vendor/module 1.0.0 [output] [--no-compress] [--no-assets]
```

| Argument / Flag | Description |
| --- | --- |
| `vendor/module` | Module code to pack |
| `1.0.0` | Version to pack |
| `[output]` | Optional output path (defaults to `packages/`) |
| `--no-compress` | Skip PHAR compression |
| `--no-assets` | Exclude asset files from the archive |

The resulting `.phar` file can be published to a repository or manually copied to another project's `packages/` directory.

[[Sites-Configuration|← PreviousSites Configuration]]
[[Repository-Publishing|Next →Repository & Publishing]]
