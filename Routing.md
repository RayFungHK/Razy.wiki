# Routing



Razy provides multiple types of URL routing and command registration through the **Agent**. This includes **lazy routes** for simple path-based matching, **regex routes** for URL parameter capture, **HTTP method filtering** for RESTful endpoints, **shadow routes** for internal-only endpoints, **API commands** for cross-module communication, **bridge commands** for cross-distributor calls, and **script registration** for CLI-only routes.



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



## HTTP Method Filtering



Both lazy routes and regex routes support HTTP method prefixes for RESTful routing. Prefix the route string with an HTTP method followed by a space to restrict which request methods the route will match.



### Syntax



```

METHOD /path

```



If no prefix is given, the route matches **any** HTTP method (wildcard `*`).



### Supported Methods



| Method | Description |

| --- | --- |

| `GET` | Read / retrieve |

| `POST` | Create / submit |

| `PUT` | Replace entirely |

| `PATCH` | Partial update |

| `DELETE` | Remove |

| `HEAD` | Headers only |

| `OPTIONS` | CORS preflight / capabilities |

| `*` | Any method (default) |



### With Lazy Routes



```php

$agent->addLazyRoute([

    '/'              => 'main',      // Any method

    'GET /users'     => 'list',      // GET only

    'POST /users'    => 'create',    // POST only

    'DELETE /users'  => 'remove',    // DELETE only

]);

```



### With Nested Lazy Routes



HTTP method prefixes can be applied at **any nesting level** of a nested route array. A method prefix on a parent key is **inherited** by all its children unless a child declares its own prefix.



**Method on the parent key** — all children inherit `POST`:



```php

$agent->addLazyRoute(['POST api' => [

    'fetch'  => 'fetch',   // POST api/fetch  → ./api/fetch.php

    'add'    => 'add',     // POST api/add    → ./api/add.php

    'delete' => 'delete',  // POST api/delete → ./api/delete.php

]]);

```



**Method on individual leaf keys** — only the prefixed leaves are restricted:



```php

$agent->addLazyRoute(['api' => [

    'fetch'       => 'fetch',   // *    api/fetch  → ./api/fetch.php

    'POST add'    => 'add',     // POST api/add    → ./api/add.php

    'POST delete' => 'delete',  // POST api/delete → ./api/delete.php

]]);

```



**Override inherited method** — a child prefix takes precedence over the parent:



```php

$agent->addLazyRoute(['GET api' => [

    'list'        => 'list',    // GET  api/list   → ./api/list.php  (inherited)

    'POST create' => 'create',  // POST api/create → ./api/create.php (overridden)

]]);

```



**Deep nesting** — the method propagates through all levels:



```php

$agent->addLazyRoute(['POST api' => [

    'v1' => [

        'create' => 'create',  // POST api/v1/create → ./api/v1/create.php

    ],

]]);

```



**Multi-method prefix** — pipe-separated methods also work:



```php

$agent->addLazyRoute(['GET|POST form' => [

    'submit' => 'submit',  // GET|POST form/submit → ./form/submit.php

]]);

```



> **📝 Note:** The method prefix is stripped from the key before building the file path, so the handler file location is always clean (no `POST` in the directory name).



### With Regex Routes



```php

$agent->addRoute('GET /users/(:d)', 'view');       // GET /users/42

$agent->addRoute('PUT /users/(:d)', 'update');      // PUT /users/42

$agent->addRoute('DELETE /users/(:d)', 'delete');   // DELETE /users/42

$agent->addRoute('/users/(:d)', 'any_method');      // Any method

```



### Multi-Method Routes



Use pipe (`|`) to allow multiple methods on a single route:



```php

$agent->addRoute('GET|POST /form', 'handle_form');

$agent->addRoute('PUT|PATCH /users/(:d)', 'update_user');

```



### Using the Route Object



The `Route` class provides a fluent `method()` setter for method constraints:



```php

use Razy\Route;



$route = (new Route('handler'))->method('POST');

$agent->addRoute('/api/submit', $route);



// Chain with other Route methods

$route = (new Route('handler'))

    ->method('PUT')

    ->name('user.update')

    ->middleware($authMiddleware);

$agent->addRoute('/users/(:d)', $route);

```



> **⚠️ Priority:** When both a method prefix and a `Route` object's `method()` are set, the Route object's method takes precedence (unless it is wildcard `*`).



### How Matching Works



1. The method check happens **first**, before any path matching — efficient early rejection.

2. Routes with method `*` match any HTTP request method.

3. In CLI mode, `$requestMethod` is `'CLI'`, so only wildcard routes match HTTP-method-filtered routes are skipped.

4. Method matching is case-insensitive at registration (`'post'` → stored as `'POST'`).



## Regex Routes (URL Parameter Capture)



Use `addRoute()` when you need to capture URL parameters like IDs, slugs, or custom patterns:



```php

// MUST have leading slash → absolute path from site root

// Parentheses for capture → (:d) captures, :d just matches

$agent->addRoute('/module/user/(:d)', 'user');

$agent->addRoute('/module/article/(:a)', 'article');

$agent->addRoute('/module/tag/(:[a-z0-9-]{1,30})', 'tag');

```



## Pattern Tokens



| Token | Matches | Example |

| --- | --- | --- |

| `:a` | Any non-slash characters | `hello-world_123` |

| `:d` | Digits 0-9 | `42` |

| `:w` | Word characters (a-zA-Z, 0-9, _) | `Widget_1` |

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



Shadow routes delegate URL handling to **another module's** controller closure while keeping the original URL unchanged. The URL is still matched and reachable — only the *executor* changes. This is useful for delegating part of your URL space to a different module without the user seeing a redirect.



```php

public function __onInit(Agent $agent): bool

{

    // Delegate /admin to the admin_panel module's 'dashboard' closure

    $agent->addShadowRoute('/admin', 'vendor/admin_panel', 'dashboard');



    // If $path is omitted, the route name is used as the target path

    $agent->addShadowRoute('/reports', 'vendor/reporting');

    return true;

}

```



| Parameter | Type | Description |

| --- | --- | --- |

| `$route` | `string` | The URL path to match (prefixed with the current module's alias) |

| `$moduleCode` | `string` | The target module code to delegate execution to (cannot be self) |

| `$path` | `string` | The closure path in the target module's controller (defaults to `$route`) |



At dispatch time, the matched route's `routedInfo` includes `'is_shadow' => true`, and the target module's closure is executed instead of the registering module's.



> **💡 Tip:** Shadow routes are ideal for delegating URL segments to specialized modules (e.g. admin panels, reporting dashboards) without URL redirects.



## Event System Integration



Routing works closely with the [[Event System|Event-System]]. Modules can listen for events dispatched by other modules during routing, allowing cross-module reactions without tight coupling.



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



> **📝 Note:** **See also:** The [[Event System|Event-System]] page covers event dispatching, listener priority, and the full event lifecycle.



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



> **📝 Note:** **See also:** The [[Cross-Module API|Cross-Module-API]] page covers the full API command lifecycle, return values, and error handling.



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



> **📝 Note:** **See also:** The [[Sites Configuration|Sites-Configuration]] page covers how to configure distributors and bridge settings between them.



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



CLI scripts are invoked through the Razy CLI tool. See [[CLI Commands|CLI-Commands]] for usage details.



## Route Registration Summary



| Method | Purpose | Accessible Via |

| --- | --- | --- |

| `addLazyRoute()` | Path-segment based URL routing | HTTP |

| `addRoute()` | Regex URL routing with parameter capture | HTTP |

| Method prefix (`GET /path`) | HTTP method filtering on lazy/regex routes | HTTP |

| `Route::method()` | Fluent HTTP method constraint on Route objects | HTTP |

| `addShadowRoute()` | URL delegation to another module | Internal only |

| `addAPICommand()` | Cross-module callable endpoints | Internal API |

| `addBridgeCommand()` | Cross-distributor callable endpoints | Internal bridge |

| `addScript()` | CLI-only route registration | CLI only |



[[← PreviousAgent|Agent]]

[[Next → Event System|Event-System]]

