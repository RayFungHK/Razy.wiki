# Architecture



Razy is a **multi-site, distributor-based modular PHP framework** designed for manageable development environments. It supports web, CLI, and FrankenPHP worker modes.



## Execution Flow



main.php→Bootstrap→Application→Domain→Distributor→Modules→Controller



## Request Lifecycle Diagram



The following diagram shows the full path of an HTTP request through the framework:



```

┌────────────────────────────────────────────────────────────┐

│                     HTTP Request                           │

└──────────────────────────┬─────────────────────────────────┘

                           │

┌──────────────────────────┴─────────────────────────────────┐

│ main.php / index.php                                        │

│ →Detect execution mode (WEB_MODE / CLI_MODE / WORKER_MODE) │

│ →Include bootstrap, autoloader                             │

└──────────────────────────┬─────────────────────────────────┘

                           │

┌──────────────────────────┴─────────────────────────────────┐

│ Application                                                 │

│ →Parse sites.inc.php                                       │

│ →Match host/domain →create Domain                         │

│ →Initialize DI Container                                   │

└──────────────────────────┬─────────────────────────────────┘

                           │

┌──────────────────────────┴─────────────────────────────────┐

│ Domain                                                      │

│ →Match URL path →select Distributor config                │

└──────────────────────────┬─────────────────────────────────┘

                           │

┌──────────────────────────┴─────────────────────────────────┐

│ Distributor                                                 │

│ →ModuleScanner scans shared/ and sites/ module folders     │

│ →PrerequisiteResolver checks dependencies & conflicts      │

│ →Load modules in dependency order                          │

└──────────────────────────┬─────────────────────────────────┘

                           │

┌──────────────────────────┴─────────────────────────────────┐

│ Module Lifecycle                                            │

│ 1. __onInit(Agent)    →Register routes, APIs, events       │

│ 2. __onLoad(Agent)    →Cross-module preloading             │

│ 3. __onDispatch()     →Pre-requirement hook                │

│ 4. __onRequire()      →Validation gate                     │

│ 5. $agent->await()    →Async callbacks                     │

│ 6. __onReady()        →Post-setup, safe API access         │

└──────────────────────────┬─────────────────────────────────┘

                           │

┌──────────────────────────┴─────────────────────────────────┐

│ RouteDispatcher                                             │

│ →Match URL against registered routes (lazy/regex/shadow)   │

│ →Select matching module →call __onRouted()                │

│ →Load route handler →call __onEntry()                     │

│ →Execute controller closure                                │

└──────────────────────────┬─────────────────────────────────┘

                           │

┌──────────────────────────┴─────────────────────────────────┐

│ Response / Cleanup                                          │

│ →Output rendered (Template, JSON, etc.)                    │

│ →__onDispose() called on all loaded modules                │

└────────────────────────────────────────────────────────────┘

```



## Execution Modes



| Mode | Trigger | Description |

| --- | --- | --- |

| `WEB_MODE` | HTTP request | Apache/Nginx with .htaccess rewriting. Creates Application, matches domain, routes URL. |

| `CLI_MODE` | `php Razy.phar <cmd>` | Terminal commands: build, init, validate, runapp, install, etc. |

| `WORKER_MODE` | FrankenPHP | Persistent worker using `frankenphp_handle_request()` in a while loop. |



## Core Classes



### Application



Manages multi-site configuration and domain-to-distributor routing. Parses `sites.inc.php`, matches domains/paths, creates Distributors. Uses lazy initialization — no I/O in the constructor.



```php

// Web mode entry

$app = new Application();

$app->host('localhost:8080');

$app->query($urlQuery);



// Access the DI Container

$container = $app->getContainer();

```



### Container (DI)



Lightweight dependency injection container with auto-wiring, transient/singleton/instance bindings, and alias support. Implements **PSR-11** (`Psr\Container\ContainerInterface`).



```php

use Razy\Container;

use Razy\Contract\ContainerInterface;



// Bind a service

$container->bind(MyService::class, fn() => new MyService());



// Singleton (shared instance)

$container->singleton(CacheService::class);



// Register an existing instance

$container->instance(ContainerInterface::class, $container);



// Resolve with auto-wiring

$service = $container->make(MyService::class);



// PSR-11 compatible

$service = $container->get(MyService::class);   // throws ContainerNotFoundException if not found

$exists  = $container->has(MyService::class);   // bool

```



The Container is automatically populated with core framework services during Application bootstrap (PluginManager, etc.) and is passed to Distributors and Modules for dependency resolution.



### Domain



Intermediary connecting Application to Distributor. Matches URL path to the correct distributor configuration.



### Distributor



Central orchestrator for module lifecycle, routing, and API management. Each distributor is an isolated environment with its own modules, routes, and data. Delegates responsibilities to dedicated sub-objects:



- **ModuleRegistry** — tracks loaded modules, API registrations, lifecycle queue

- **ModuleScanner** — filesystem scanning for module discovery and autoloading

- **PrerequisiteResolver** — package version constraints and conflict resolution

- **RouteDispatcher** — route registration and URL matching/dispatching



Key responsibilities:

- Scans and loads modules in dependency order

- Manages module lifecycle (init — load — require — ready)

- Registers and matches routes (lazy, regex, shadow)

- Handles cross-module API calls and event dispatching

- Supports tagging: `distCode@tag` for version switching

- Uses `ConfigLoader` for mockable configuration file loading



## Module Lifecycle



| Stage | Method | Purpose |

| --- | --- | --- |

| 1. Initialize | `__onInit(Agent)` | Register routes, APIs, events. Return false to unload. |

| 2. Queue | `__onLoad(Agent)` | Cross-module preloading. Return false to dequeue. |

| 3. Dispatch | `__onDispatch()` | Before verifying module requirements. Return false to remove from queue. |

| 4. Validate | `__onRequire()` | Pre-execution validation. Return false to block. |

| 5. Await | `$agent->await()` | Async callbacks between require and ready. |

| 6. Ready | `__onReady()` | Post-async setup. Safe API access. |

| 7. Routed | `__onRouted()` | URL query matched this module. |

| 8. Entry | `__onEntry()` | Handler about to execute. |

| 9. Dispose | `__onDispose()` | Cleanup after route/script completed. |



## Distributor Architecture



```

sites/

→?→ mysite/                         # Distributor

→  →?→ dist.php                    # Config: modules, tags, greedy mode

→  →?→ vendor/

→  →  →?→ my_module/

→  →      →?→ module.php          # Module metadata

→  →      →?→ default/            # Version folder

→  →          →?→ package.php     # Package config & deps

→  →          →?→ controller/     # Route handlers

→  →          →?→ view/           # Templates (.tpl)

→  →          →?→ plugins/        # Custom plugins

→  →          →?→ api/            # API command handlers

→  →          →?→ webassets/      # JS, CSS, images

→  →          →?→ src/            # Library source code

→  →?→ data/                       # Distributor data storage

shared/

→?→ module/                         # Cross-distributor modules

    →?→ vendor/

        →?→ shared_module/

```



## PHAR Packaging



The entire framework is distributed as a single `Razy.phar` file. The autoloader checks the project root first, then falls back to PHAR, allowing class overrides without modifying core files.



## Autoloading Strategy



1. **PSR-4**: Classes in `src/library/Razy/` map to `Razy\` namespace

2. **Two-layer resolution**: Project root — PHAR fallback

3. **Module libraries**: Each module can have its own `src/` folder for classes

4. **Composer isolation**: Per-distributor Composer packages in `autoload/` folder



## Design Patterns



| Pattern | Usage |

| --- | --- |

| Dependency Injection Container | PSR-11 Container with auto-wiring, singleton/transient bindings |

| Semantic Exception Hierarchy | 17 typed exceptions replacing generic `Error` throws |

| Strategy Pattern (SQL Builders) | SelectSyntaxBuilder, InsertSyntaxBuilder, etc. for SQL generation |

| Anonymous Controller Classes | Modules load controllers as anonymous classes at runtime |

| Closure-based Method Loading | Route handlers, API commands loaded from PHP files returning closures |

| Plugin Trait | Shared plugin system across Template, Collection, Statement, Pipeline |

| Provider/Consumer API | Cross-module integration via named API commands |

| EventEmitter | Decoupled inter-module communication |

| Simple Syntax Parsers | Shorthand DSLs for WHERE clauses, JOINs, updates, version comparison |

| Service Locator (ConfigLoader) | Mockable configuration file loading for testability |

| Distributor Isolation | Each distributor runs independently with own modules and config |

| Lazy Initialization | Application, ModuleInfo defer I/O until first access |



## Exception Hierarchy



Razy uses a semantic exception system for precise error handling:



```

RuntimeException

→?→ HttpException

→  →?→ RedirectException         # HTTP redirect (replaces exit())

→  →?→ NotFoundException         # 404 Not Found

→?→ ConfigurationException        # Site/module config errors

→?→ DatabaseException

→  →?→ ConnectionException       # DB connection failures

→  →?→ QueryException            # SQL execution errors

→?→ TemplateException             # Template parsing/rendering

→?→ ModuleException

→  →?→ ModuleLoadException       # Module load failures

→  →?→ ModuleConfigException     # Invalid module config

→?→ CacheException                # Cache driver errors

→?→ NetworkException

→  →?→ FTPException              # FTP operation errors

→  →?→ SSHException              # SSH/SFTP errors

→?→ ContainerException (PSR-11)

→  →?→ ContainerNotFoundException

```



## PSR Compliance



| Standard | Status |

| --- | --- |

| PSR-4 (Autoloading) | → Composer autoload |

| PSR-11 (Container) | → `ContainerInterface extends Psr\Container\ContainerInterface` |

| PSR-12 (Coding Style) | → php-cs-fixer configured |

| PSR-16 (Simple Cache) | → `CacheInterface extends Psr\SimpleCache\CacheInterface` |



[[← Previous Installation|Installation]] [[Next →  Module System|Module-System]]

