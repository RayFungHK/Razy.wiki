# Quick Start (5 Minutes)

> **Goal:** Get Razy running and execute your first module — no web server, no domain config, no database. Just PHP + a terminal.

**Prerequisites:** PHP 8.2+ with `ext-zip`, `ext-curl`, `ext-json`, and Composer.

---

## 1. Install & Build

```bash
mkdir my-app && cd my-app
composer require rayfunghk/razy
php Razy.phar build
php Razy.phar init dist mysite
```

You now have a working Razy environment with a distributor called `mysite`.

## 2. Create a Module (4 files)

Create these files inside `sites/mysite/`:

### sites/mysite/app/hello/module.php

```php
<?php
return [
    'module_code' => 'app/hello',
    'name'        => 'Hello',
    'author'      => 'Me',
    'version'     => '1.0.0',
];
```

### sites/mysite/app/hello/default/package.php

```php
<?php
return [
    'version' => '1.0.0',
];
```

### sites/mysite/app/hello/default/controller/hello.php

```php
<?php
namespace Razy\Module\hello;

use Razy\Agent;
use Razy\Controller;

return new class extends Controller {
    public function __onInit(Agent $agent): bool
    {
        $agent->addRoute('/', 'index');
        $agent->addRoute('/greet/(:a)', 'greet');
        return true;
    }
};
```

### sites/mysite/app/hello/default/controller/hello.index.php

```php
<?php
return function (): void {
    echo 'Hello, World!' . PHP_EOL;
};
```

### sites/mysite/app/hello/default/controller/hello.greet.php

```php
<?php
return function (string $name): void {
    echo "Hello, {$name}!" . PHP_EOL;
};
```

## 3. Run It

Use `runapp` to test instantly — no web server needed:

```bash
php Razy.phar runapp mysite
```

You'll see the interactive shell prompt:

```
[mysite]> run /hello/
Hello, World!

[mysite]> run /hello/greet/Razy
Hello, Razy!

[mysite]> routes
# Shows all registered routes

[mysite]> modules
# Shows loaded modules with version info

[mysite]> exit
```

> **That's it!** You just created a module with two routes and tested it without configuring a web server, domain, or database.

## What Just Happened?

| File | Purpose |
| --- | --- |
| `module.php` | Declares the module's identity — `module_code` must match the directory path |
| `default/package.php` | Version-level configuration — can declare dependencies, API name, Composer requires |
| `hello.php` | Controller — registers routes in `__onInit()`. Filename matches module name. |
| `hello.index.php` | Route handler — the closure runs when `/hello/` is visited |
| `hello.greet.php` | Route handler with parameter — `(:a)` captures an alphanumeric segment |

## What's Next?

- **[[Installation]]** — Full installation guide with requirements
- **[[Tutorial|Getting-Started-Tutorial]]** — Build a multi-page site with templates, JSON API, and routing (10 min)
- **[[Learning Roadmap|Roadmap]]** — Structured path through all framework features
- **[[Module-System]]** — Lifecycle hooks, versioning, dependencies
- **[[Routing]]** — Lazy routes, regex routes, URL parameters

---

Prev: — | Next: [[Installation]]
