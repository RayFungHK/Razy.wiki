# Installation

## Requirements

| Requirement | Version |
| --- | --- |
| PHP | 8.2 or higher |
| ext-zip | Required |
| ext-curl | Required |
| ext-json | Required |
| Composer | Latest recommended |

## Install via Composer

```bash
composer require rayfunghk/razy
```

## Build the Environment

After installing, use the Razy CLI to build the working environment:

```bash
# Build Razy environment (creates required directories)
php Razy.phar build

# Initialize a new distributor
php Razy.phar init dist mysite

# Generate .htaccess rewrite rules (Apache/Nginx)
php Razy.phar rewrite mysite
```

> **ℹ️ Note:** Always run `php Razy.phar rewrite` after creating a new distributor, adding/removing sites, domains, or aliases.

## Directory Structure

After building, your project will have this structure:

```
├── Razy.phar              # Framework binary
├── config.inc.php         # Global configuration
├── sites.inc.php          # Domain → distributor mapping
├── index.php              # Web entry point
├── .htaccess              # Apache rewrite rules
├── shared/
│   └── module/            # Cross-distributor modules
├── sites/
│   └── mysite/            # Your distributor
│       ├── dist.php       # Distributor config
│       └── vendor/        # Modules
│           └── module/
│               ├── module.php
│               └── default/
│                   ├── package.php
│                   └── controller/
└── data/                  # Global data storage
```

## Site Configuration

Map domains to distributors in `sites.inc.php`:

```
return [
    'domains' => [
        'localhost' => [
            '/mysite' => 'mysite',
            '/dev'    => 'mysite@dev',     // Tag version
        ],
        'example.com' => [
            '/' => 'production',
        ],
    ],
];
```

## Distributor Configuration

Each distributor has a `dist.php` controlling modules and behavior:

```
return [
    'dist'             => 'mysite',
    'global_module'    => true,
    'autoload_shared'  => true,
    'greedy'           => false,
    'modules' => [
        '*' => [
            'vendor/my_module' => 'default',
        ],
        'dev' => [
            'vendor/my_module' => '0.1.0',
        ],
    ],
];
```

## Interactive Shell

Test your distributor without configuring `sites.inc.php`:

```bash
# Start interactive shell
php Razy.phar runapp mysite

# With a specific tag
php Razy.phar runapp mysite@dev
```

Inside the shell you can run routes, list modules, call APIs, and more.

## GitHub Module Installer

```bash
# Install from GitHub (main branch)
php Razy.phar install owner/repo

# Install specific branch
php Razy.phar install owner/repo@develop

# Install latest release
php Razy.phar install owner/repo --release

# Install from private repository
php Razy.phar install owner/private --token=ghp_yourtoken
```

[[Home|
← Previous
Introduction
]]
[[Architecture|
Next →
Architecture
]]
