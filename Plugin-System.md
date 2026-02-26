# Plugin System

Razy uses a shared `PluginTrait` to add plugin loading capabilities to core classes. Plugins extend the functionality of Template, Collection, Statement, and other components through lazy-loaded PHP closures.

## PluginTrait

Classes that use `PluginTrait` gain the `loadPlugin()` method, which searches a structured plugin directory to load closures on demand.

```php
use Razy\PluginTrait;

class MyComponent {
    use PluginTrait;

    public function doSomething() {
        $plugin = $this->loadPlugin('validator', 'email');
        if ($plugin) {
            return $plugin($data);
        }
    }
}
```

## Classes Using Plugins

| Class | Plugin Types | Location |
| --- | --- | --- |
| `Template` | Modifiers, Functions, Custom Functions | `src/plugins/template/` |
| `Statement` | Builder plugins | `src/plugins/statement/` |
| `Collection` | Filter plugins | `src/plugins/collection/` |

## Template Plugins

### Modifiers

Template modifiers transform output in the rendering pipeline. They are invoked with the pipe `|` operator in template tags.

```
src/plugins/template/modifier/
?œâ??€ upper.php
?œâ??€ lower.php
?œâ??€ escape.php
?œâ??€ trim.php
?œâ??€ nl2br.php
?œâ??€ json.php
?œâ??€ base64.php
?œâ??€ md5.php
?œâ??€ number_format.php
?œâ??€ date.php
?œâ??€ default.php
?œâ??€ truncate.php
?”â??€ url_encode.php
```

A modifier plugin file returns a closure:

```php
// modifier/upper.php
return function($value): string {
    return strtoupper((string) $value);
};
```

### Function Tags

Function plugins provide control flow and utility within templates. Called using `{@functionName ...}` syntax.

```
src/plugins/template/function/
?œâ??€ if.php
?œâ??€ include.php
?œâ??€ url.php
?”â??€ asset.php
```

## Statement Builder Plugins

Builder plugins extend the Statement query builder with named sub-interfaces:

```php
$builder = $statement->builder('search', $searchTerm);
// Adds search-specific WHERE conditions
```

## Collection Filter Plugins

Filter plugins are invoked through the selector syntax:

```php
// filter/greaterThan.php
return function($value, $threshold): bool {
    return $value > (int) $threshold;
};

// Usage: $collection('items.*:greaterThan(price, 100)')
```

## Global Plugin Directory

Shared plugins are loaded from `plugins/` directories in the workspace. Module-specific plugins go in the module's own `plugins/` folder:

```
playground/plugins/
?œâ??€ template/
??  ?œâ??€ modifier/
??  ?”â??€ function/
?œâ??€ statement/
??  ?”â??€ builder/
?”â??€ collection/
    ?”â??€ filter/
```

## Creating Custom Plugins

1. Identify the plugin type (modifier, function, builder, filter)
2. Create a PHP file in the appropriate directory
3. The file must `return` a `Closure`
4. The filename becomes the plugin name (without `.php`)

> **?’¡ Tip:** Plugin files are lazy-loaded ??they are only included when first referenced, keeping memory usage minimal.

[[??PreviousDOM Builder|DOM-Builder]]
[[Next ?’CLI & Terminal|CLI-Commands]]
