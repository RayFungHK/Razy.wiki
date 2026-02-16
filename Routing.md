# Routing

Razy provides multiple types of URL routing and command registration through the **Agent**. This includes **lazy routes** for simple path-based matching, **regex routes** for URL parameter capture, **shadow routes** for internal-only endpoints, **API commands** for cross-module communication, **bridge commands** for cross-distributor calls, and **script registration** for CLI-only routes.

## Lazy Routes

Lazy routes map URL path segments to controller handler files. They start with the module code and combine with the defined path:

```php
public function __onInit(Agent $agent): bool
{
    $agent->addLazyRoute([
        '/'      => 'main',      // → controller/module.main.php
        'action' => 'action',    // → controller/module.action.php
        'nested' => [
            'deep' => 'handler',  // → controller/nested/deep.php
        ],
    ]);
    return true;
}
```

## Regex Routes (URL Parameter Capture)

Use `addRoute()` when you need to capture URL parameters like IDs, slugs, or custom patterns:

```php
// MUST have leading slash — absolute path from site root
// Parentheses for capture — (:d) captures, :d just matches
$agent->addRoute('/module/user/(:d)', 'user');
$agent->addRoute('/module/article/(:a)', 'article');
$agent->addRoute('/module/tag/(:[a-z0-9-]{1,30})', 'tag');
```

## Pattern Tokens

| Token | Matches | Example |
| --- | --- | --- |
| `:a` | Any non-slash characters | `hello-world_123` |
| `:d` | Digits 0-9 | `42` |
| `:w` | Alphabets a-zA-Z | `Widget` |
| `:[regex]` | Custom character class | `:[a-z0-9-]` |
| `{n}` | Exactly n characters | `:a{6}` |
| `{min,max}` | Length range | `:a{3,10}` |

## Route Handler Files

Handler files return a closure. Captured URL parameters are passed as arguments:

```php
<?php
// controller/module.user.php
return function (string $id): void {
    header('Content-Type: application/json');
    echo json_encode(['user_id' => $id]);
};
```

## Common Mistakes

| Wrong | Correct | Issue |
| --- | --- | --- |
| `'module/user/(:d)'` | `'/module/user/(:d)'` | Missing leading slash |
| `'/module/user/:d'` | `'/module/user/(:d)'` | Missing parentheses = no capture |

## Shadow Routes

Shadow routes are hidden routes that don't appear in URL matching but can be called internally by other modules or the framework itself. They are useful for internal service endpoints that should not be exposed to external HTTP requests.

```php
public function __onInit(Agent $agent): bool
{
    // Register a shadow route — not reachable by URL, only internally
    $agent->addShadowRoute('generateReport', 'shadow/report');
    $agent->addShadowRoute('validateToken', 'shadow/validate');
    return true;
}
```

The handler file follows the same closure pattern as regular routes:

```php
<?php
// controller/shadow/module.report.php
return function (array $params): mixed {
    // Generate and return report data
    return ['status' => 'ok', 'data' => $params];
};
```

> **ℹ️ Note:** Shadow routes are ideal for internal microservice-style calls between modules where you don't want external URL access.

## Event System Integration

Routing works closely with the [[Event-System|Event System]]. Modules can listen for events dispatched by other modules during routing, allowing cross-module reactions without tight coupling.

In your module's `__onInit`, use `$agent->listen()` to subscribe to events by name and bind them to handler files:

```php
public function __onInit(Agent $agent): bool
{
    // Listen for cross-module events
    $agent->listen('user/login', 'event/on_login');
    $agent->listen('order/placed', 'event/on_order');
    return true;
}
```

The handler file receives the event data and can act on it:

```php
<?php
// controller/event/module.on_login.php
return function (mixed $eventData): void {
    // React to the user/login event
    error_log('User logged in: ' . $eventData['username']);
};
```

> **ℹ️ Note:** **See also:** The [[Event-System|Event System]] page covers event dispatching, listener priority, and the full event lifecycle.

## API Commands

API commands allow modules to expose callable endpoints that other modules can invoke programmatically, without needing URL-based routing. This is the primary mechanism for structured cross-module communication.

Register API commands in `__onInit` using `addAPICommand()`:

```php
public function __onInit(Agent $agent): bool
{
    // Register API commands for this module
    $agent->addAPICommand('getUser', 'api/get_user');
    $agent->addAPICommand('listUsers', 'api/list_users');
    return true;
}
```

The handler file for an API command returns a closure:

```php
<?php
// controller/api/module.get_user.php
return function (mixed ...$args): mixed {
    $userId = $args[0] ?? null;
    // Fetch and return user data
    return ['id' => $userId, 'name' => 'John Doe'];
};
```

Other modules call API commands using `$this->api()`:

```php
// From another module's controller handler
$user = $this->api('user_module', 'getUser', 42);
// Returns: ['id' => 42, 'name' => 'John Doe']
```

> **ℹ️ Note:** **See also:** The [[Cross-Module-API|Cross-Module API]] page covers the full API command lifecycle, return values, and error handling.

## Bridge Commands

Bridge commands enable cross-distributor communication. When multiple distributors are configured (e.g., separate sites sharing the same Razy installation), bridge commands allow modules in one distributor to call registered handlers in another via an internal bridge mechanism.

Register bridge commands in `__onInit` using `addBridgeCommand()`:

```php
public function __onInit(Agent $agent): bool
{
    // Register a bridge command accessible from other distributors
    $agent->addBridgeCommand('syncData', 'bridge/sync');
    $agent->addBridgeCommand('healthCheck', 'bridge/health');
    return true;
}
```

The handler file returns a closure that processes the bridge request:

```php
<?php
// controller/bridge/module.sync.php
return function (mixed ...$args): mixed {
    // Handle cross-distributor data sync
    return ['synced' => true, 'timestamp' => time()];
};
```

> **ℹ️ Note:** **See also:** The [[Sites-Configuration|Sites Configuration]] page covers how to configure distributors and bridge settings between them.

## Script Registration

Script registration allows modules to register CLI-only routes that are accessible exclusively through the Razy command-line interface. These routes are not reachable via HTTP requests.

```php
public function __onInit(Agent $agent): bool
{
    // Register CLI-only script commands
    $agent->addScript('migrate', 'script/migrate');
    $agent->addScript('seed', 'script/seed');
    return true;
}
```

The handler file works like any other route handler:

```php
<?php
// controller/script/module.migrate.php
return function (mixed ...$args): void {
    echo "Running database migration...\n";
    // Perform migration logic
};
```

CLI scripts are invoked through the Razy CLI tool. See [[CLI-Commands|CLI Commands]] for usage details.

## Route Registration Summary

| Method | Purpose | Accessible Via |
| --- | --- | --- |
| `addLazyRoute()` | Path-segment based URL routing | HTTP |
| `addRoute()` | Regex URL routing with parameter capture | HTTP |
| `addShadowRoute()` | Internal-only hidden routes | Internal only |
| `addAPICommand()` | Cross-module callable endpoints | Internal API |
| `addBridgeCommand()` | Cross-distributor callable endpoints | Internal bridge |
| `addScript()` | CLI-only route registration | CLI only |

[[Agent|← PreviousAgent]]
[[Event-System|Next →Event System]]
