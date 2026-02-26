# CLI Commands

Razy provides a comprehensive command-line interface through `Razy.phar`. All commands follow the pattern `php Razy.phar <command> [arguments] [options]`.

## Setup & Environment

Commands for initializing and inspecting the Razy environment.

### `build`

Set up the Razy environment in the specified directory. Creates `config/`, `plugins/`, `sites/`, `shared/` directories and writes `sites.inc.php`, `index.php`, `repository.inc.php`, and `.htaccess`.

```bash
# Usage
php Razy.phar build [path]
```

| Argument | Required | Description |
| --- | --- | --- |
| `path` | No | Target directory. Defaults to current working directory. |

```bash
# Initialize Razy in the current directory
php Razy.phar build

# Initialize in a specific directory
php Razy.phar build /var/www/myproject
```

### `version`

Display the current Razy version.

```bash
php Razy.phar version
```

```bash
# Output
Razy v1.0-beta
```

### `help`

Show all available CLI commands and their descriptions.

```bash
php Razy.phar help
```

## Site Management

Commands for managing site mappings, domain aliases, and rewrite rules.

### `set`

Create or update a site mapping. Maps a fully-qualified domain name (with optional path) to a distributor code. The `-i` flag initializes the distributor folder with `dist.php`.

```bash
# Usage
php Razy.phar set <fqdn> <distcode> [-i]
```

| Argument / Option | Required | Description |
| --- | --- | --- |
| `<fqdn>` | Yes | Domain and optional path (e.g., `example.com`, `example.com/api`) |
| `<distcode>` | Yes | Distributor code to map the domain to |
| `-i` | No | Initialize the distributor folder with `dist.php` |

```bash
# Map example.com to the "main" distributor
php Razy.phar set example.com main

# Map with path and initialize distributor folder
php Razy.phar set example.com/api api_dist -i
```

### `remove`

Remove a site mapping from `sites.inc.php`.

```bash
# Usage
php Razy.phar remove <fqdn>
```

| Argument | Required | Description |
| --- | --- | --- |
| `<fqdn>` | Yes | The domain/path mapping to remove |

```bash
php Razy.phar remove example.com/api
```

### `link`

Create a domain alias so that one domain points to another (e.g., `www.example.com` → `example.com`).

```bash
# Usage
php Razy.phar link <alias> <domain>
```

| Argument | Required | Description |
| --- | --- | --- |
| `<alias>` | Yes | The alias domain name |
| `<domain>` | Yes | The target domain to point to |

```bash
php Razy.phar link www.example.com example.com
```

### `unlink`

Remove a domain alias.

```bash
# Usage
php Razy.phar unlink <alias>
```

| Argument | Required | Description |
| --- | --- | --- |
| `<alias>` | Yes | The alias domain name to remove |

```bash
php Razy.phar unlink www.example.com
```

### `rewrite`

Rebuild server routing configuration from the current sites configuration in `sites.inc.php`. Supports Apache `.htaccess` (default) and Caddy/FrankenPHP `Caddyfile` output.

```bash
# Usage
php Razy.phar rewrite [--caddy] [--no-worker] [--document-root=PATH]
```

| Option | Required | Description |
| --- | --- | --- |
| `--caddy` | No | Generate `Caddyfile` instead of `.htaccess` |
| `--no-worker` | No | Disable FrankenPHP worker mode (Caddy only) |
| `--document-root=PATH` | No | Set server document root (Caddy only, default: `/app/public`) |

```bash
# Rebuild Apache .htaccess (default)
php Razy.phar rewrite

# Generate Caddyfile with FrankenPHP worker mode
php Razy.phar rewrite --caddy

# Caddyfile in standard mode (no worker)
php Razy.phar rewrite --caddy --no-worker

# Caddyfile with custom document root
php Razy.phar rewrite --caddy --document-root=/var/www/html
```

See [[Caddy Worker Mode|Caddy-Worker-Mode]] for details on the generated Caddyfile structure.

## Module Management

Commands for installing, searching, syncing, and validating modules.

### `install`

Download and install modules from a GitHub repository. Supports multiple repository formats and version selection options.

```bash
# Usage
php Razy.phar install <repository> [target_path] [options]
```

| Argument / Option | Required | Description |
| --- | --- | --- |
| `<repository>` | Yes | Repository reference: `owner/repo`, `owner/repo@version`, or full URL |
| `[target_path]` | No | Installation directory. Defaults to current distributor path. |
| `--latest`, `-l` | No | Install the latest release version |
| `--stable`, `-s` | No | Install the latest stable release |
| `--version=VER`, `-v=VER` | No | Install a specific version |
| `--branch=NAME`, `-b=NAME` | No | Install from a specific branch |
| `--from-repo`, `-r` | No | Install from configured repository source |
| `--name=NAME`, `-n=NAME` | No | Override the module folder name |
| `--dist=CODE`, `-d=CODE` | No | Target distributor code for installation |
| `--token=TOKEN` | No | GitHub personal access token for private repos |
| `--yes`, `-y` | No | Skip confirmation prompts |

```bash
# Install from GitHub shorthand
php Razy.phar install rayfunghk/my-module

# Install a specific version
php Razy.phar install rayfunghk/my-module@1.2.0

# Install latest stable into a specific distributor
php Razy.phar install rayfunghk/auth-module --stable --dist=main
```

### `search`

Search for modules in configured repositories.

```bash
# Usage
php Razy.phar search <query> [--verbose] [--refresh]
```

| Argument / Option | Required | Description |
| --- | --- | --- |
| `<query>` | Yes | Search keyword or module name pattern |
| `--verbose` | No | Show detailed module information |
| `--refresh` | No | Force refresh the repository index cache |

```bash
php Razy.phar search auth --verbose
```

### `sync`

Sync modules from a distributor's `repository.inc.php` configuration. Downloads and updates modules to match the declared versions.

```bash
# Usage
php Razy.phar sync <distributor> [--dry-run] [--yes] [-v]
```

| Argument / Option | Required | Description |
| --- | --- | --- |
| `<distributor>` | Yes | Distributor code to sync |
| `--dry-run` | No | Preview changes without installing |
| `--yes` | No | Skip confirmation prompts |
| `-v` | No | Verbose output |

```bash
# Preview what would be synced
php Razy.phar sync main --dry-run

# Sync and auto-confirm
php Razy.phar sync main --yes
```

### `compose`

Install required Composer-compatible libraries and dependencies for a distributor. The command collects all `prerequisite` entries from every loaded module's `package.php`, resolves version constraints, downloads packages from Packagist (or a configured transport), and extracts them into the distributor's isolated autoload directory.

```bash
# Usage
php Razy.phar compose <distcode>
```

| Argument | Required | Description |
| --- | --- | --- |
| `<distcode>` | Yes | Distributor code to install dependencies for |

**What happens when you run `compose`:**

1. The `PrerequisiteResolver` scans every module loaded by the target distributor and collects all `prerequisite` entries.
2. Version constraints from multiple modules are merged. Conflicts (incompatible constraints for the same package) are reported as errors.
3. The `PackageManager` fetches package metadata and downloads distribution archives.
4. Packages are extracted into `autoload/{distcode}/` with PSR-4/PSR-0 namespace mapping.
5. Installed versions are recorded in `autoload/lock.json`, scoped by distributor code.

```bash
php Razy.phar compose main
# →Collects prerequisites from all 'main' modules
# →Downloads & extracts packages
# →Writes autoload/lock.json
```

### `inspect`

Inspect a distributor's configuration, mapped domains, and installed modules.

```bash
# Usage
php Razy.phar inspect <distcode> [--details] [--modules-only] [--domains-only]
```

| Argument / Option | Required | Description |
| --- | --- | --- |
| `<distcode>` | Yes | Distributor code to inspect |
| `--details`, `-d` | No | Show detailed configuration |
| `--modules-only`, `-m` | No | Show only installed modules |
| `--domains-only` | No | Show only mapped domains |

```bash
# Full inspection
php Razy.phar inspect main --details

# List modules only
php Razy.phar inspect main -m
```

### `validate`

Validate module files and registered routes. Checks that `package.php`, `module.php`, and route closures are properly configured. The `--generate` flag creates dummy files for any missing closures.

```bash
# Usage
php Razy.phar validate <distcode> [module_code] [options]
```

| Argument / Option | Required | Description |
| --- | --- | --- |
| `<distcode>` | Yes | Distributor code containing the module(s) |
| `[module_code]` | No | Specific module code to validate (defaults to all) |
| `-g`, `--generate` | No | Generate dummy files for missing closures |
| `-v` | No | Verbose output |
| `--domain=NAME` | No | Validate routes for a specific domain context |

```bash
# Validate all modules in distributor
php Razy.phar validate main

# Validate a specific module and generate missing files
php Razy.phar validate main vendor/auth --generate
```

### `scaffold`

Generate a complete module skeleton from a single command. Creates `module.php`, `package.php`, main controller, and index route handler with optional API, template, and event examples.

```bash
# Usage
php Razy.phar scaffold <module_code> [options]
```

| Argument / Option | Required | Description |
| --- | --- | --- |
| `<module_code>` | Yes | Module code in `vendor/name` format (e.g., `app/hello`) |
| `-d <dist>` | No | Target distributor code (creates under `sites/<dist>/`) |
| `-s` | No | Create as a shared module (under `shared/module/`) |
| `-n <name>` | No | Module display name (default: derived from module_code) |
| `-a <author>` | No | Author name (default: "Your Name") |
| `-desc <text>` | No | Module description |
| `-v <version>` | No | Module version (default: 1.0.0) |
| `--with-api` | No | Include an API command example |
| `--with-template` | No | Include a template view example |
| `--with-event` | No | Include an event listener example |
| `--full` | No | Generate all optional files (api + template + event) |

```bash
# Generate a minimal module in a distributor
php Razy.phar scaffold app/hello -d mysite

# Generate with all optional files
php Razy.phar scaffold app/blog -d mysite --full

# Generate a shared module with custom name
php Razy.phar scaffold shared/auth -s -n "Auth Module"

# Generate with template and API only
php Razy.phar scaffold app/dashboard -d mysite --with-template --with-api
```

**Generated structure (minimal):**

```
app/hello/
+-- module.php                    # Module identity
+-- default/
    +-- package.php                # Package configuration
    +-- controller/
        +-- hello.php              # Main controller (routes, APIs, events)
        +-- hello.index.php        # Index route handler
```

**Generated structure (--full):**

```
app/hello/
+-- module.php
+-- default/
    +-- package.php
    +-- view/
    |   +-- index.tpl              # Template file
    +-- controller/
        +-- hello.php
        +-- hello.index.php
        +-- api/
            +-- hello.hello.php    # API command handler
```

> **Tip:** After scaffolding, test immediately with `php Razy.phar runapp <dist>` then type `run /hello/` in the interactive shell.

## Packaging & Publishing

Commands for creating distributable packages and publishing to repositories.

### `pack`

Package a module as a `.phar` archive for distribution. The module code format is `vendor/module` or `dist@vendor/module`.

```bash
# Usage
php Razy.phar pack <module_code> <version> [output_path] [options]
```

| Argument / Option | Required | Description |
| --- | --- | --- |
| `<module_code>` | Yes | Module code: `vendor/module` or `dist@vendor/module` |
| `<version>` | Yes | Version string for the package (e.g., `1.0.0`) |
| `[output_path]` | No | Output directory for the `.phar` file |
| `--no-compress` | No | Skip compression of the archive |
| `--no-assets` | No | Exclude asset files from the package |

```bash
# Package a module
php Razy.phar pack rayfung/auth 1.0.0

# Package from a specific distributor with custom output
php Razy.phar pack main@rayfung/auth 2.1.0 ./packages --no-compress
```

### `publish`

Generate the repository index from packaged modules and optionally push to GitHub.

```bash
# Usage
php Razy.phar publish [packages_path] [options]
```

| Argument / Option | Required | Description |
| --- | --- | --- |
| `[packages_path]` | No | Path to the packages directory |
| `--push` | No | Push generated index to the configured GitHub repository |
| `--branch=NAME` | No | Target branch for the push |
| `--dist=CODE` | No | Limit publishing to a specific distributor |
| `--include-shared` | No | Include shared modules in the index |
| `--scan` | No | Scan for new packages before publishing |
| `--cleanup` | No | Remove orphaned entries from the index |
| `--dry-run` | No | Preview changes without writing or pushing |
| `--force` | No | Force overwrite existing index entries |
| `-v` | No | Verbose output |

```bash
# Generate index and push
php Razy.phar publish --push

# Dry-run with scanning and verbose output
php Razy.phar publish ./packages --scan --dry-run -v
```

## Runtime & Debugging

Commands for running routes, interactive debugging, and inter-distributor communication.

### `run`

Execute a route as if it were an HTTP request. Useful for testing route handlers from the command line.

```bash
# Usage
php Razy.phar run <hostname/path>
```

| Argument | Required | Description |
| --- | --- | --- |
| `<hostname/path>` | Yes | The hostname and path to simulate (e.g., `example.com/api/users`) |

```bash
php Razy.phar run example.com/api/users
```

### `runapp`

Launch an interactive shell for a distributor. Provides a REPL-like interface for testing routes, listing modules, and exploring the application.

```bash
# Usage
php Razy.phar runapp <dist_code[@tag]>
```

| Argument | Required | Description |
| --- | --- | --- |
| `<dist_code[@tag]>` | Yes | Distributor code, optionally with a tag (e.g., `main`, `main@dev`) |

**Built-in commands** available inside the interactive shell:

| Command | Description |
| --- | --- |
| `help` | Show available shell commands |
| `routes` | List all registered routes |
| `modules` | List loaded modules |
| `api` | List available cross-module API endpoints |
| `run <path>` | Execute a route within the shell |
| `exit` | Exit the interactive shell |

```bash
# Launch interactive shell for the "main" distributor
php Razy.phar runapp main

# Example session
Razy v1.0-beta Interactive Shell [main]
> modules
> run /api/users
> exit
```

### `routes`

List all registered routes and their associated closures for a distributor.

```bash
# Usage
php Razy.phar routes <distcode> [module_code] [options]
```

| Argument / Option | Required | Description |
| --- | --- | --- |
| `<distcode>` | Yes | Distributor code |
| `[module_code]` | No | Filter routes by specific module |
| `-v` | No | Verbose output with closure details |
| `-r`, `--regex` | No | Show route regex patterns |
| `-a`, `--api` | No | Show only API routes |
| `--domain=NAME` | No | Filter routes for a specific domain |
| `--module=CODE` | No | Filter routes by module code |

```bash
# List all routes
php Razy.phar routes main

# Show regex patterns for API routes
php Razy.phar routes main --regex --api
```

### `bridge`

Execute internal API commands across distributors via a JSON payload. Used for inter-distributor communication.

```bash
# Usage
php Razy.phar bridge <json_payload>
```

| Argument | Required | Description |
| --- | --- | --- |
| `<json_payload>` | Yes | JSON string containing the API command and parameters |

```bash
php Razy.phar bridge '{"dist":"main","command":"user.list","params":{"page":1}}'
```

## Utilities

Miscellaneous utility commands.

### `generate-skills`

Generate `skills.md` documentation files from the current project structure. Creates a comprehensive architecture summary for LLM-assisted development.

```bash
php Razy.phar generate-skills
```

## Quick Reference

| Category | Command | Description |
| --- | --- | --- |
| **Setup** | `build [path]` | Initialize Razy environment |
|  | `version` | Show version |
|  | `help` | List all commands |
| **Sites** | `set <fqdn> <dist> [-i]` | Map domain to distributor |
|  | `remove <fqdn>` | Remove site mapping |
|  | `link <alias> <domain>` | Create domain alias |
|  | `unlink <alias>` | Remove domain alias |
|  | `rewrite [--caddy] [--no-worker]` | Rebuild .htaccess or Caddyfile |
| **Modules** | `install <repo> [path] [opts]` | Install module from GitHub |
|  | `search <query>` | Search repositories |
|  | `sync <dist>` | Sync modules from config |
|  | `compose <dist>` | Install dependencies |
|  | `inspect <dist>` | Inspect distributor |
|  | `validate <dist> [module]` | Validate module files |
|  | `scaffold <module_code> [opts]` | Generate module skeleton |
| **Packaging** | `pack <module> <ver>` | Create .phar package |
|  | `publish [path] [opts]` | Publish repository index |
| **Runtime** | `run <host/path>` | Execute a route |
|  | `runapp <dist>` | Interactive shell |
|  | `routes <dist>` | List routes |
|  | `bridge <json>` | Cross-distributor API call |
| **Utilities** | `generate-skills` | Generate skills.md |

[[← PreviousCaddy Worker Mode|Caddy-Worker-Mode]]
[[Next → API Reference|API-Reference]]
