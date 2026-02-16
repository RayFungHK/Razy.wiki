# Event System

Razy's event system enables decoupled inter-module communication using an EventEmitter pattern. Modules can fire events and other modules can listen and respond.

## Event Name Format

```
'vendor/module_code:event_name'
```

> **ℹ️ Note:** Event names must include the full module code with vendor prefix, followed by a colon and the event name.

## Listening for Events

Register event listeners in `__onInit()` using `$agent->listen()`:

```php
public function __onInit(Agent $agent): bool
{
    // Returns bool: true if target module is loaded
    $isLoaded = $agent->listen(
        'demo/event_demo:user_registered',
        function($userData) {
            return [
                'status'   => 'received',
                'user'     => $userData['name'],
                'receiver' => 'event_receiver',
            ];
        }
    );
    return true;
}
```

## Firing Events

Fire events from controller methods using `$this->trigger()`:

```php
// In a controller method or route handler
$emitter = $this->trigger('user_registered');
$emitter->resolve($userData);
$responses = $emitter->getAllResponse();
```

## EventEmitter API

| Method | Description |
| --- | --- |
| `resolve(...$args)` | Broadcast event data to all listeners |
| `getAllResponse()` | Get array of all listener return values |
| `getResponse(int $index)` | Get specific listener response by index |
| `getListenerCount()` | Number of registered listeners |

## Expected Response Structure

```json
{
    "success": true,
    "event": "vendor/module:event_name",
    "data": { ... },
    "listeners": 1,
    "responses": [
        { "receiver": "other_module", "action": "handled" }
    ]
}
```

> **💡 Tip:** Use inline closures for event handlers. File-based handlers may not load correctly due to a known framework issue in `fireEvent`.

[[Routing|← PreviousRouting]]
[[Cross-Module-API|Next →Cross-Module API]]
