# Template Engine



Razy's template engine renders HTML using parameter tags, modifiers, function tags, and a block-based structure system. It supports recursive rendering, reusable template blocks, conditional wrappers, parameter bubbling, and an extensible plugin architecture.



## Loading Templates



Create a `Template` instance with a base directory, then load individual template files to obtain a `Source` object. The root `Entity` is retrieved from the source.



```php

use Razy\Template;

use Razy\Exception\TemplateException;



// Create a Template manager with a base directory

$tpl = new Template('/path/to/templates');



// Load a template file → returns a Source object

$source = $tpl->load('page.tpl');



// Get the root Entity for assigning parameters and creating blocks

$root = $source->getRoot();



// Quick-load a standalone file without plugins or manager context

$source = Template::LoadFile('/absolute/path/to/file.tpl');



// Error handling → template errors throw TemplateException

try {

    $source = $tpl->load('missing.tpl');

} catch (TemplateException $e) {

    // Handle template parsing/loading error

}

```



## Parameter Tags



Parameter tags insert dynamic values into templates. They use curly braces with a `$` prefix and support dot-path access, modifiers, and fallback chains.



### Basic Variable



```php

<!-- Simple variable replacement -->

{$username}

```



### Dot-Path Access



Traverse nested arrays or objects using dot notation:



```php

<!-- Access nested values -->

{$user.profile.avatar}

{$config.database.host}

```



### Quoted Key Access



Use single quotes around keys that contain special characters, hyphens, or dots:



```php

<!-- Keys with special characters -->

{$data.'content-type'}

{$headers.'X-Custom-Header'}

```



### Modifiers



Apply transformations to a value using the arrow operator `->`. Modifiers can accept colon-separated arguments:



```php

<!-- Single modifier -->

{$title->upper}



<!-- Modifier with arguments -->

{$items->join:, }



<!-- Chained modifiers -->

{$description->trim->capitalize}

```



### Fallback Chain



Use the pipe `|` operator to provide fallback values. The first non-empty value is used:



```php

<!-- Returns first non-empty value -->

{$nickname|$username|$defaultName}

```



### Template Comments



Comments are stripped during rendering and never appear in the output:



```php

<!-- Template comment → not rendered -->

{# This is a comment and will not appear in the output}

```



## Built-in Modifiers



Modifiers transform parameter values during rendering. Apply them with the `->` arrow operator. Arguments are passed after a colon.



| Modifier | Description | Example |

| --- | --- | --- |

| `addslashes` | Escape single quotes, double quotes, and backslashes | `{$text->addslashes}` |

| `alphabet` | Convert number to letter (1→A, 2→B, 27→AA, etc.) | `{$index->alphabet}` |

| `capitalize` | Capitalize the first letter of the string | `{$name->capitalize}` |

| `gettype` | Return the PHP type name of the value | `{$value->gettype}` |

| `join` | Join array values with a separator (arg: separator string) | `{$tags->join:, }` |

| `lower` | Convert string to lowercase | `{$name->lower}` |

| `nl2br` | Convert newline characters to `<br>` tags | `{$bio->nl2br}` |

| `trim` | Trim leading and trailing whitespace | `{$input->trim}` |

| `upper` | Convert string to uppercase | `{$code->upper}` |



**Note:** These are the built-in modifiers. Custom modifiers can be added via the [[Plugin System|Plugin-System]] by placing modifier files in your module's plugin directory.



## Block Types



Blocks define structural regions within templates. Each block type has a specific purpose and rendering behaviour.



### START / END — Repeatable Block



The standard block type. Each call to `newBlock()` creates a new instance that is rendered in sequence. Use for lists, table rows, or any repeated content.



```php

<!-- Template: list.tpl -->

<ul>

<!-- START item -->

  <li>{$name} → {$role}</li>

<!-- END item -->

</ul>

```



```php

// PHP

$source = $tpl->load('list.tpl');

$root   = $source->getRoot();



foreach ($users as $user) {

    $entity = $root->newBlock('item');

    $entity->assign([

        'name' => $user['name'],

        'role' => $user['role'],

    ]);

}



echo $root->process();

```



### TEMPLATE — Reusable Block



A read-only block definition that is **not rendered** directly in the output. It serves as a reusable component that can be referenced via the `{@template:name}` function tag or instantiated with `newBlock()`. Useful for defining reusable partials like cards, badges, or rows.



```html

<!-- Define a reusable template block -->

<!-- TEMPLATE badge -->

  <span class="badge badge-{$color}">{$label}</span>

<!-- END badge -->



<!-- Reference it via function tag with parameters -->

{@template:badge color=green label=Active}

{@template:badge color=red label=Inactive}

```



```php

// PHP: You can also instantiate TEMPLATE blocks programmatically

$badge = $root->newBlock('badge');

$badge->assign(['color' => 'blue', 'label' => 'Pending']);

```



### WRAPPER — Conditional Wrapper



A wrapper block only renders if it contains child entities. This is perfect for container elements like `<ul>` or `<table>` that should not appear when their list is empty.



```html

<!-- WRAPPER notification-list -->

<div class="notifications">

  <h3>Notifications</h3>

  <ul>

  <!-- START notification -->

    <li>{$message}</li>

  <!-- END notification -->

  </ul>

</div>

<!-- END notification-list -->

```



```php

// PHP: If no notifications exist, the entire wrapper is hidden

if (count($notifications) > 0) {

    foreach ($notifications as $msg) {

        $root->newBlock('notification-list.notification')

             ->assign('message', $msg);

    }

}

// If $notifications is empty, the <div class="notifications"> block

// is completely omitted from output → no empty container rendered.

```



### INCLUDE — External File



Include the contents of another template file at the position of the tag. The included file is parsed and merged into the current template's block structure.



```html

<!-- Include an external template file -->

<!-- INCLUDE partials/header.tpl -->



<div class="content">

  {$body}

</div>



<!-- INCLUDE partials/footer.tpl -->

```



### RECURSION — Self-Referencing Block



A recursion block references its parent block definition, enabling tree and nested data structures like menus, file trees, or threaded comment systems.



```php

<!-- Template: tree.tpl -->

<ul>

<!-- START node -->

  <li>

    {$label}

    <!-- RECURSION children -->

  </li>

<!-- END node -->

</ul>

```



```php

// PHP: Build a nested tree recursively

function buildTree($entity, $items) {

    foreach ($items as $item) {

        $node = $entity->newBlock('node');

        $node->assign('label', $item['name']);

        if (!empty($item['children'])) {

            buildTree($node, $item['children']);

        }

    }

}



buildTree($root, $menuItems);

```



### USE — Reference Parent Block



The `USE` block references a block definition from the parent template scope. This allows child templates to access and reuse blocks defined at a higher level.



```html

<!-- Parent template defines a reusable block -->

<!-- TEMPLATE card -->

  <div class="card">{$content}</div>

<!-- END card -->



<!-- Child block references it -->

<!-- START section -->

  <!-- USE card -->

<!-- END section -->

```



## Built-in Function Tags



Function tags provide control-flow and dynamic rendering logic directly inside templates. They use the `{@ }` syntax.



### def — Define a Variable



Define a local variable within the current template scope:



```json

{@def name="siteName" value="My Website"}



<!-- Use it later -->

<title>{$siteName}</title>

```



### each — Iterate Arrays



Loop over an array parameter. Inside the loop, special variables are available:



| Variable | Description |

| --- | --- |

| `{$_index}` | Zero-based numeric index of the current iteration |

| `{$_key}` | The current array key |

| `{$_value}` | The current array value |



```json

{@each source=$colors as="color"}

  <div style="background:{$color}">

    {$_index}: {$_key} = {$_value}

  </div>

{/each}

```



### if / else — Conditional Rendering



Conditionally render content based on parameter values. Supports multiple operators and compound conditions.



#### Operators



| Operator | Meaning | Example |

| --- | --- | --- |

| `=` | Equals | `{@if $role=admin}` |

| `!=` | Not equals | `{@if $status!=active}` |

| `>` | Greater than | `{@if $count>0}` |

| `<` | Less than | `{@if $age<18}` |

| `>=` | Greater or equal | `{@if $score>=90}` |

| `<=` | Less or equal | `{@if $qty<=0}` |

| `^=` | Ends with | `{@if $file^=.pdf}` |

| `$=` | Starts with | `{@if $url$=https}` |

| `|=` | Contains | `{@if $text|=error}` |

| `!` | NOT (negate) | `{@if !$isHidden}` |



#### Compound Conditions



Combine multiple conditions with `,` (AND) or `|` (OR). Use parentheses for grouping:



```php

<!-- AND: both must be true -->

{@if $role=admin,$active=1}

  <button>Admin Panel</button>

{/if}



<!-- OR: either can be true -->

{@if $role=admin|$role=moderator}

  <span>Staff Member</span>

{/if}



<!-- With else -->

{@if $loggedIn=1}

  <p>Welcome, {$username}!</p>

{@else}

  <p>Please <a href="/login">log in</a>.</p>

{/if}



<!-- Grouped conditions with parentheses -->

{@if ($role=admin|$role=editor),$verified=1}

  <button>Publish</button>

{/if}

```



### repeat — Repeat Content



Repeat a block of content a fixed number of times. The `{$_index}` variable (zero-based) is available inside:



```json

{@repeat length=5}

  <div class="star" data-index="{$_index}">→/div>

{/repeat}

```



### template — Render a Template Block



Render a `TEMPLATE` block inline, passing parameters as attributes. This is the function-tag counterpart to the `TEMPLATE` block type:



```html

<!-- Define the template block -->

<!-- TEMPLATE alert -->

  <div class="alert alert-{$type}">{$message}</div>

<!-- END alert -->



<!-- Render it with parameters -->

{@template:alert type=success message=Operation complete}

{@template:alert type=warning message=Check your input}

```



## Entity System



The `Entity` class represents a single instance of a block. It provides methods for assigning parameters, creating child blocks, and processing output.



### Parameter Scope Hierarchy



The template engine resolves parameters through a 4-level scope chain (narrowest to widest):



```

Entity (narrowest) →Block →Source →Template (widest)

```



If a parameter is not found at the Entity scope, resolution walks upward through Block, then Source, then Template. Narrower scope always wins.



| Method | Return | Description |

| --- | --- | --- |

| `assign($param, $value)` | `Entity` | Set parameter at entity (instance) scope. Value is copied immediately. |

| `bind($param, &$value)` | `Entity` | Bind a parameter by reference. Value is **deferred** → not resolved until `process()` is called. |

| `newBlock($name, $id)` | `Entity` | Create a child entity in the named sub-block |

| `process()` | `string` | Render this entity and its children to HTML |

| `hasBlock($name)` | `bool` | Check if a sub-block exists |

| `getEntity($block, $id)` | `Entity|null` | Get an entity by block name and ID |

| `getEntities($block)` | `array` | Get all entities in a sub-block |

| `find($path)` | `array` | Find entities by dot-path |

| `detach()` | `Entity` | Remove this entity from its parent |

| `getValue($param)` | `mixed` | Get parameter value (resolves upward: Entity → Block → Source → Template) |



```php

// Complete Entity usage example

$source = $tpl->load('dashboard.tpl');

$root   = $source->getRoot();



// Assign parameters to root (available to all children via bubbling)

$root->assign('pageTitle', 'Dashboard');



// Create block instances

foreach ($widgets as $id => $widget) {

    $entity = $root->newBlock('widget', $id);

    $entity->assign($widget);

}



// Get a specific entity later

$specific = $root->getEntity('widget', 'stats');



// Render

echo $root->process();

```



### assign() vs bind()



Both methods set parameters, but differ in **when** the value is resolved:



| Method | Timing | Behavior |

| --- | --- | --- |

| `assign($name, $value)` | Immediate | Copies the value at call time |

| `bind($name, &$var)` | Deferred | Stores a reference pointer; value resolves at render time |



```php

$total = 0;

$source->bind('total', $total);



foreach ($items as $item) {

    $root->newBlock('row')->assign($item);

    $total += $item['price'];

}



// {$total} reflects the final accumulated value at render time

echo $source->output();

```



## Template Class API



| Method | Description |

| --- | --- |

| `load(string $path)` | Load a template file relative to the base directory, returns `Source` |

| `assign($param, $value)` | Set manager-scope (global) parameters. Value is copied immediately. |

| `bind($param, &$value)` | Bind a reference variable at manager scope. Value is **deferred** → not resolved until render time. |

| `addQueue(Source $src, string $name)` | Queue a source for named output section |

| `outputQueued(array $sections)` | Render all queued sections in order |

| `getTemplate(string $name)` | Get a globally registered template block |

| `loadTemplate($name, $path)` | Load and register a global template block |

| `loadPlugin($type, $name)` | Load a modifier or function tag plugin |



## Static Helpers



| Method | Description |

| --- | --- |

| `Template::ParseContent($content, $params)` | Parse parameter tags in an arbitrary string with given values |

| `Template::GetValueByPath($value, $path)` | Dot-path value accessor for nested arrays and objects |

| `Template::LoadFile($path)` | Quick-load a template file without plugins or manager context |

| `Template::ReadComment($path)` | Extract `{# ... }` comment blocks from a template file |



---



## Common Mistakes



| Problem | Cause | Fix |

| --- | --- | --- |

| Block not rendered | Missing `<!-- END blockName -->` | Ensure every `<!-- BEGIN -->` has a matching `<!-- END -->` |

| Modifier ignored | Writing `{variable\|modifier}` | Use `{$variable\|modifier}` → the `$` prefix is required |

| Assigned value shows old data | Using `assign()` instead of `bind()` | Use `bind()` to pass a reference; value updates at render time |

| Plugin not loaded | Plugin file not in the search path | Register with `loadPlugin()` or place in the configured directory |

| Nested include shows blank | Inner template has unresolved tags | Assign parameters to the correct `Source` scope |



[[← PreviousCollection|Collection]]

[[Next → DOM Builder|DOM-Builder]]

