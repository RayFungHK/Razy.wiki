# Architecture

Razy is a **multi-site, distributor-based modular PHP framework** designed for manageable development environments. It supports web, CLI, and FrankenPHP worker modes.

## Execution Flow

main.php→Bootstrap→Application→Domain→Distributor→Modules→Controller

## Execution Modes

| Mode | Trigger | Description |
| --- | --- | --- |
| `WEB_MODE` | HTTP request | Apache/Nginx with .htaccess rewriting. Creates Application, matches domain, routes URL. |
| `CLI_MODE` | `php Razy.phar <cmd>` | Terminal commands: build, init, validate, runapp, install, etc. |
| `WORKER_MODE` | FrankenPHP | Persistent worker using `frankenphp_handle_request()` in a while loop. |

## Core Classes

### Application

Manages multi-site configuration and domain-to-distributor routing. Parses `sites.inc.php`, matches domains/paths, creates Distributors.

```php
// Web mode entry
$app = new Application();
$app->host('localhost:8080');
$app->query($urlQuery);
```

### Domain

Intermediary connecting Application to Distributor. Matches URL path to the correct distributor configuration.

### Distributor

Central orchestrator for module lifecycle, routing, and API management. Each distributor is an isolated environment with its own modules, routes, and data.

- Scans and loads modules in dependency order
- Manages module lifecycle (init → load → require → ready)
- Registers and matches routes (lazy, regex, shadow)
- Handles cross-module API calls and event dispatching
- Supports tagging: `distCode@tag` for version switching

## Module Lifecycle

| Stage | Method | Purpose |
| --- | --- | --- |
| 1. Initialize | `__onInit(Agent)` | Register routes, APIs, events. Return false to unload. |
| 2. Queue | `__onLoad(Agent)` | Cross-module preloading. Return false to dequeue. |
| 3. Validate | `__onRequire()` | Pre-execution validation. Return false to block. |
| 4. Await | `$agent->await()` | Async callbacks between require and ready. |
| 5. Ready | `__onReady()` | Post-async setup. Safe API access. |
| 6. Routed | `__onRouted()` | URL query matched this module. |
| 7. Entry | `__onEntry()` | Handler about to execute. |

## Distributor Architecture

```
sites/
├── mysite/                         # Distributor
│   ├── dist.php                    # Config: modules, tags, greedy mode
│   ├── vendor/
│   │   └── my_module/
│   │       ├── module.php          # Module metadata
│   │       └── default/            # Version folder
│   │           ├── package.php     # Package config & deps
│   │           ├── controller/     # Route handlers
│   │           ├── view/           # Templates (.tpl)
│   │           ├── plugin/         # Custom plugins
│   │           ├── api/            # API command handlers
│   │           ├── webasset/       # JS, CSS, images
│   │           └── src/            # Library source code
│   └── data/                       # Distributor data storage
shared/
└── module/                         # Cross-distributor modules
    └── vendor/
        └── shared_module/
```

## PHAR Packaging

The entire framework is distributed as a single `Razy.phar` file. The autoloader checks the project root first, then falls back to PHAR, allowing class overrides without modifying core files.

## Autoloading Strategy

1. **PSR-4**: Classes in `src/library/Razy/` map to `Razy\` namespace
2. **Two-layer resolution**: Project root → PHAR fallback
3. **Module libraries**: Each module can have its own `src/` folder for classes
4. **Composer isolation**: Per-distributor Composer packages in `autoload/` folder

## Design Patterns

| Pattern | Usage |
| --- | --- |
| Anonymous Controller Classes | Modules load controllers as anonymous classes at runtime |
| Closure-based Method Loading | Route handlers, API commands loaded from PHP files returning closures |
| Plugin Trait | Shared plugin system across Template, Collection, Statement, FlowManager |
| Provider/Consumer API | Cross-module integration via named API commands |
| EventEmitter | Decoupled inter-module communication |
| Simple Syntax Parsers | Shorthand DSLs for WHERE clauses, JOINs, updates, version comparison |
| Distributor Isolation | Each distributor runs independently with own modules and config |

[[Installation|
← Previous
Installation
]]
[[Module-System|
Next →
Module System
]]
