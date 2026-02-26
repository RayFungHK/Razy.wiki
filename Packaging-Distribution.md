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

```php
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

```php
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
{vendor}/my-module/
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

```php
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

## PackageManager & Transports

The `PackageManager` class handles downloading, extracting, and version-locking Composer-compatible packages from any repository that follows the standard Packagist metadata structure. It is **transport-agnostic** — the same repository layout works over HTTP, FTP, SFTP, SMB, or a local filesystem.

### Supported Transports

| Transport | Class | Protocol | Requires |
| --- | --- | --- | --- |
| **HTTP/HTTPS** | `HttpTransport` | Packagist, Satis, Private Packagist, any HTTP mirror | cURL |
| **FTP/FTPS** | `FtpTransport` | FTP mirror with TLS support | `ext-ftp` |
| **SFTP** | `SftpTransport` | SSH-based secure file transfer | `ext-ssh2` |
| **SMB/CIFS** | `SmbTransport` | Windows network shares, Samba | UNC paths or `smb://` stream |
| **Local** | `LocalTransport` | Local directory or mounted drive | — |

All transports implement `PackageTransportInterface`. You can create a custom transport by implementing this interface.

### Required Mirror Structure

Any mirror (regardless of protocol) must expose the standard Composer repository layout:

```
{repository-root}/
├── p2/
│   └── vendor/
│       └── package.json     // Package metadata (same as Packagist)
└── dist/
    └── vendor/
        └── package/
            └── x.y.z.zip      // Distribution archive
```

### Usage Examples

**Default (HTTP/Packagist):**

```php
use Razy\PackageManager;

// Uses Packagist by default — no transport argument needed
$pm = new PackageManager($distributor, 'vendor/package', '^1.0');
$pm->fetch();
$pm->validate();
```

**Custom HTTP mirror:**

```php
use Razy\PackageManager;
use Razy\PackageManager\HttpTransport;

$transport = new HttpTransport('https://packages.example.com');
$pm = new PackageManager($distributor, 'vendor/package', '^1.0', null, $transport);
```

**FTP mirror:**

```php
use Razy\PackageManager\FtpTransport;

$transport = new FtpTransport(
    host: 'ftp.example.com',
    username: 'deploy',
    password: 'secret',
    secure: true,       // FTPS (TLS)
    basePath: '/packages',
);
```

**SFTP (SSH):**

```php
use Razy\PackageManager\SftpTransport;

// Password authentication
$transport = new SftpTransport(
    host: 'sftp.example.com',
    username: 'deploy',
    password: 'secret',
    basePath: '/var/packages',
);

// Public-key authentication
$transport = new SftpTransport(
    host: 'sftp.example.com',
    username: 'deploy',
    basePath: '/var/packages',
    privateKey: '/home/deploy/.ssh/id_rsa',
    publicKey: '/home/deploy/.ssh/id_rsa.pub',
);
```

**SMB network share (Windows / Samba):**

```php
use Razy\PackageManager\SmbTransport;

$transport = new SmbTransport(
    sharePath: '\\\\fileserver\\packages',
    username: 'DOMAIN\\deploy',
    password: 'secret',
);
```

**Local filesystem:**

```php
use Razy\PackageManager\LocalTransport;

$transport = new LocalTransport('/mnt/mirror/composer');
```

### Setting a Global Default Transport

Instead of passing a transport each time, you can set a global default at bootstrap time. All `PackageManager` instances created without an explicit transport parameter will use this default:

```php
use Razy\PackageManager;
use Razy\PackageManager\FtpTransport;

// Set once at application bootstrap
PackageManager::setDefaultTransport(new FtpTransport(
    host: 'mirror.internal',
    username: 'deploy',
    password: 'secret',
    basePath: '/composer',
));

// All subsequent instances use the FTP transport automatically
$pm = new PackageManager($distributor, 'vendor/package', '^2.0');
```

### Creating a Custom Transport

Implement the `PackageTransportInterface` to add support for any protocol:

```php
use Razy\Contract\PackageTransportInterface;

class S3Transport implements PackageTransportInterface
{
    public function fetchMetadata(string $packageName): ?array { /* ... */ }
    public function download(string $url, string $dest, ?Closure $progress = null): bool { /* ... */ }
    public function getScheme(): string { return 's3'; }
}
```

## Complete Packaging Example

Here's a full end-to-end workflow for creating and distributing a module:

```php
// Step 1: Create module.php at vendor/blog/module.php
return [
    'module_code' => 'vendor/blog',
    'name'        => 'Blog Module',
    'author'      => 'My Team',
    'description' => 'A simple blog with CRUD operations',
    'version'     => '1.2.0',
];
```

```php
// Step 2: Create package.php at vendor/blog/default/package.php
return [
    'module_code'  => 'vendor/blog',
    'author'       => 'My Team',
    'description'  => 'Blog module — default version',
    'version'      => '1.2.0',
    'api_name'     => 'blog',
    'alias'        => 'blog',
    'shadow_asset' => false,
    'require'      => [
        'vendor/auth'     => '>=1.0.0',
        'vendor/database' => '>=2.0.0',
    ],
];
```

```php
// Step 3: Main controller at vendor/blog/default/controller/blog.php
return new class extends Controller {
    protected function __onInit(Agent $agent): bool
    {
        $agent->addRoute('/', 'index');
        $agent->addRoute('/post/(:d)', 'post');
        $agent->addAPICommand('getPost', 'api/getPost');
        return true;
    }
};
```

```bash
# Step 4: Pack the module
php Razy.phar pack vendor/blog 1.2.0
# → packages/vendor/blog/1.2.0.phar

# Step 5: Publish to repository
php Razy.phar publish --scan --push
```

[[Sites-Configuration|← PreviousSites Configuration]]
[[Repository-Publishing|Next →Repository & Publishing]]
