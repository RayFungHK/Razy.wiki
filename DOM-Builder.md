# DOM Builder

The `DOM` class provides a fluent, chainable API for building HTML elements in PHP. Each DOM instance represents a single HTML node with attributes, classes, children, and text content.

## Creating Elements

```php
use Razy\DOM;

// Basic element
$div = new DOM('div');

// With name and id
$form = new DOM('form', 'login-form');
```

## Setting Attributes

```php
$input = (new DOM('input'))
    ->setAttribute('type', 'email')
    ->setAttribute('placeholder', 'Enter email')
    ->setAttribute([
        'required'    => true,
        'autofocus'   => true,
        'maxlength'   => 255,
    ])
    ->setVoidElement(true);
```

## CSS Classes

```php
$card = (new DOM('div'))
    ->addClass('card')
    ->addClass(['shadow', 'rounded'])
    ->removeClass('shadow');
```

## Nesting & Children

```php
$list = (new DOM('ul'))->addClass('nav');

$item1 = (new DOM('li'))->setText('Home');
$item2 = (new DOM('li'))->setText('About');

$list->append($item1)
     ->append($item2);

// Prepend moves to front
$logo = (new DOM('li'))->addClass('logo');
$list->prepend($logo);
```

## Data Attributes

```php
$el = (new DOM('div'))
    ->setDataset('user-id', 42)
    ->setDataset([
        'role'   => 'admin',
        'active' => 'true',
    ]);
// Renders: <div data-user-id="42" data-role="admin" data-active="true"></div>
```

## Rendering to HTML

```php
// saveHTML() or __toString()
$html = $list->saveHTML();

// Or just echo (uses __toString)
echo $list;
```

## Full API Reference

| Method | Return | Description |
| --- | --- | --- |
| `addClass(array|string $class)` | `DOM` | Add one or more CSS classes |
| `removeClass(array|string $class)` | `DOM` | Remove CSS class(es) |
| `setAttribute(string|array $attr, mixed $value)` | `DOM` | Set HTML attribute(s) |
| `getAttribute(string $attr)` | `mixed` | Get attribute value |
| `hasAttribute(string $attr)` | `bool` | Check attribute exists |
| `removeAttribute(string $attr)` | `DOM` | Remove an attribute |
| `append(DOM $dom)` | `DOM` | Append child element |
| `prepend(DOM $dom)` | `DOM` | Prepend child element |
| `setText(string $text)` | `DOM` | Set/append text content |
| `setTag(string $tag)` | `DOM` | Change element tag name |
| `getTag()` | `string` | Get tag name |
| `setName(mixed $value)` | `DOM` | Set the `name` attribute |
| `setDataset(string|array $param, mixed $value)` | `DOM` | Set `data-*` attributes |
| `setVoidElement(bool $enable)` | `DOM` | Mark as self-closing (<br />) |
| `saveHTML()` | `string` | Generate full HTML string |
| `getHTMLValue(mixed $value)` | `string` | HTML-escape a value |

## Complex Example

```php
$table = (new DOM('table'))
    ->addClass(['data-table', 'striped'])
    ->setAttribute('border', 0);

$thead = (new DOM('thead'));
$tr    = (new DOM('tr'));
foreach (['ID', 'Name', 'Email'] as $col) {
    $tr->append((new DOM('th'))->setText($col));
}
$thead->append($tr);
$table->append($thead);

echo $table->saveHTML();
```

[[← PreviousTemplate Engine|Template-Engine]]
[[Next → Plugin System|Plugin-System]]
