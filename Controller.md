# Controller



Every module's main class extends `Razy\Controller`. It provides lifecycle hooks for responding to framework events and utility methods for templates, routing, APIs, and more.



## Module Lifecycle



When the framework boots, each module goes through a well-defined lifecycle. Override the hooks below to plug into each stage.



\_\_onInit → \_\_onLoad → \_\_onDispatch → \_\_onRequire → \_\_onReady → \_\_onRouted/\_\_onScriptReady → \_\_onEntry → \_\_onDispose



## Lifecycle Hooks



All hooks are optional. Override only the ones you need.



### `__onInit(Agent $agent): bool`



Called when the module is first scanned. This is where you register routes, listen for events, add API commands, and configure plugins. Return `false` to abort loading.



> **📝 Note:** **This is the most important hook.** Every module uses it to set up its routes, event listeners, and API commands during bootstrap.



```php

public function __onInit(Agent $agent): bool

{

    // Register URL routes

    $agent->addRoute('/', 'index');

    $agent->addRoute('/user/:d', 'showUser');



    // Listen for events from other modules

    $agent->listen('user.login', 'onUserLogin');



    // Register API commands for cross-module calls

    $agent->addAPICommand('getUsers', 'apiGetUsers');



    // Register plugin loaders

    $this->registerPluginLoader(self::PLUGIN_TEMPLATE);



    return true;

}

```



### `__onLoad(Agent $agent): bool`



Called after all modules have been queued. Use for setup that depends on other modules being registered. Return `false` to abort.



> **💡 Tip:** **Typical use:** Check if required modules exist via `handshake()`, perform database migrations, or verify prerequisites.



```php

public function __onLoad(Agent $agent): bool

{

    // Verify that the auth module is available

    if (!$this->handshake('auth_module', 'Request access')) {

        return false; // Cannot run without auth

    }

    return true;

}

```



### `__onReady(): void`



Called when **all** modules are fully loaded. Safe to make cross-module API calls here.



```php

public function __onReady(): void

{

    // Safe to call other module APIs now

    $nav = $this->api('navigation')->getMenu('main');

    $this->getTemplate()->assign('mainNav', $nav);

}

```



### `__onDispatch(): bool`



Called before route dispatch verification. Return `false` to remove this module from the dispatch queue.



> **💡 Tip:** **Scenario:** Conditionally disable a module based on feature flags, license validation, or maintenance mode.



### `__onEntry(array $routedInfo): void`



Called when this module's route is matched. The `$routedInfo` array contains the matched route details. Use it to set up page-level variables.



```php

public function __onEntry(array $routedInfo): void

{

    $tpl = $this->getTemplate();

    $tpl->assign('pageTitle', 'My Module');

    $tpl->assign('currentUser', $_SESSION['user'] ?? null);

}

```



### `__onRouted(ModuleInfo $moduleInfo): void`



Called when **another** module has been matched for the current route. Useful for tracking which module handles the request or injecting shared assets.



### `__onScriptReady(ModuleInfo $module): void`



Called when another module's script is ready to execute.



### `__onAPICall(ModuleInfo $module, string $method, string $fqdn): bool`



Guard for incoming API calls. Return `false` to deny access. Use this to implement access control for your API commands.



```php

public function __onAPICall(ModuleInfo $module, string $method, string $fqdn = ''): bool

{

    // Only allow admin module to call 'deleteUser'

    if ($method === 'deleteUser' && $module->getCode() !== 'admin_module') {

        return false;

    }

    return true;

}

```



### `__onBridgeCall(string $sourceDistributor, string $command): bool`



Guard for cross-distributor bridge calls. Return `false` to deny. Called when a different site/distributor invokes a bridge command on this module.



### `__onTouch(ModuleInfo $module, string $version, string $message): bool`



Handle handshake touch requests from other modules. Return `true` to accept, `false` to reject.



### `__onRequire(): bool`



Called when another module declares this one as a prerequisite. Return `false` if not ready to serve as a dependency.



### `__onError(string $path, Throwable $exception): void`



Handle errors from route closures. Use for custom error pages, logging, or fallback rendering.



### `__onDispose(): void`



Cleanup after route execution and script completion. Close file handles, flush caches, or log metrics.



## Plugin Constants



Bitflags passed to `registerPluginLoader()` to tell the framework which plugin types your module provides.



| Constant | Value | Registers |

| --- | --- | --- |

| `PLUGIN_ALL` | `0b1111` | All plugin types at once |

| `PLUGIN_TEMPLATE` | `0b0001` | Template modifiers & function tags |

| `PLUGIN_COLLECTION` | `0b0010` | Collection processor plugins |

| `PLUGIN_PIPELINE` | `0b0100` | Pipeline action types |

| `PLUGIN_STATEMENT` | `0b1000` | Statement builder presets |



## Utility Methods



All `final public` → available in every controller.



### `loadTemplate(string $path): Source`



Load a template file relative to your module's `view/` directory. Returns a `Source` object.



```php

public function showDashboard(): void

{

    $source = $this->loadTemplate('dashboard.html');

    $source->assign('title', 'Dashboard');

    $this->view([$source]);

}

```



### `xhr(bool $returnAsArray = false): XHR`



Create an XHR response builder for JSON API endpoints.



```php

$this->xhr()

    ->data(['users' => $users])

    ->send(true, 'Users fetched');

```



### `trigger(string $event, ?callable $callback = null): EventEmitter`



Fire an event. Call `resolve()` on the returned emitter to dispatch to all listeners.



```php

$emitter = $this->trigger('user.registered');

$emitter->resolve($userData);

```



### `api(string $moduleCode): Emitter`



Get an API proxy for another module. Call methods on the emitter to execute the target module's API commands.



```php

$user = $this->api('user_module')->getUser($userId);

```



### `view(array $sources): void`



Output rendered template content from an array of `Source` objects.



### `goto(string $path, array $query = []): void`



HTTP redirect within the module. Appends query parameters if provided.



```php

$this->goto('/dashboard');

$this->goto('/search', ['q' => 'hello', 'page' => 1]);

```



### `fork(string $path, array ...$args): mixed`



Execute an internal controller method by dot-path.



### `handshake(string $modules, string $message = ''): bool`



Send a handshake to verify module availability or request access.



### `registerPluginLoader(int $flag = 0): self`



Register this module as a plugin provider using `PLUGIN_*` bitflags. The framework looks in the module's `plugins/` directory for matching files.



### Other Utility Methods



| Method | Return | Description |

| --- | --- | --- |

| `resolve(string $abstract)` | `mixed` | Resolve a service from the DI Container |

| `hasService(string $abstract)` | `bool` | Check if a service is registered in the Container |

| `getAssetPath()` | `string` | Module's webassets URL base path (e.g. `{siteURL}/webassets/{alias}/{version}/`) |

| `getDataPath(string $module = '')` | `string` | Per-distributor writable data directory. Filesystem path: `data/{domain}-{dist}/{module}`. Pass a module code to get that module's sub-folder, or empty for the distributor root. |

| `getDataPathURL(string $module = '')` | `string` | URL to data path: `{siteURL}/data/{module}`. Served via Apache rewrite rules that map to the filesystem data folder. |

| `getModuleConfig()` | `Configuration` | Module's config file as Configuration |

| `getModuleURL()` | `string` | Module's root URL |

| `getModuleInfo()` | `ModuleInfo` | Module metadata |

| `getModuleVersion()` | `string` | Version string |

| `getModuleCode()` | `string` | Module code identifier |

| `getModuleSystemPath()` | `string` | Absolute path to module |

| `getSiteURL()` | `string` | Site base URL |

| `getTemplate()` | `Template` | Global Template engine instance |

| `getRoutedInfo()` | `array` | Current matched route metadata |

| `getTemplateFilePath(string $path)` | `string` | Absolute path to a template file |



[[← PreviousModule Structure|Module-Structure]]

[[Next → Agent|Agent]]

