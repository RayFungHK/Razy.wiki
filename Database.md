# Database

Razy provides a multi-driver database abstraction supporting **MySQL**, **PostgreSQL**, and **SQLite**. The fluent `Statement` query builder generates safe, parameterised SQL for all CRUD operations. Advanced features include a powerful `WhereSyntax` for complex conditions, `TableJoinSyntax` for flexible joins, and shorthand update operators for concise column mutations.

## Connecting

```php
use Razy\Database;

// Named singleton
$db = new Database('main');

// MySQL connection
$db->connectWithDriver(Database::DRIVER_MYSQL, [
    'host'     => '127.0.0.1',
    'username' => 'root',
    'password' => 'secret',
    'database' => 'app_db',
    'port'     => 3306,
]);

// PostgreSQL connection
$db->connectWithDriver(Database::DRIVER_PGSQL, [
    'host'     => '127.0.0.1',
    'username' => 'postgres',
    'password' => 'secret',
    'database' => 'app_db',
    'port'     => 5432,
]);

// SQLite connection
$db->connectWithDriver(Database::DRIVER_SQLITE, [
    'path' => '/data/app.sqlite',
]);
```

> **ℹ️ Note:** **Driver Constants:** `Database::DRIVER_MYSQL`, `Database::DRIVER_PGSQL`, `Database::DRIVER_SQLITE`

## SELECT Queries

```php
$stmt = $db->prepare()
    ->select('u.id, u.name, u.email')
    ->from('users u')
    ->where('u.active = :active')
    ->order('<u.name')  // < = ASC, > = DESC
    ->limit(0, 20)
    ->assign(['active' => 1]);

$query = $stmt->query();
foreach ($query as $row) {
    echo $row['name'];
}
```

> **⚠️ Warning:** **Common Mistakes:**
> 
> - Use `query()` not `fetch()`
> - Use `order()` not `orderBy()`
> - `select()` takes a **single string**, not variadic args
> - ORDER direction: `<` = ASC, `>` = DESC (inside the string)

## INSERT

```php
// Shortcut method
$stmt = $db->insert('users', [
    'name'  => ':name',
    'email' => ':email',
]);
$stmt->query(['name' => 'Alice', 'email' => 'alice@example.com']);
$newId = $db->lastID();
```

## UPDATE

```php
$stmt = $db->update('users', [
    'name = :name',
    'updated_at = NOW()',
]);
$stmt->where('id = :id')
    ->query(['name' => 'Bob', 'id' => 42]);
```

## DELETE

```php
$stmt = $db->delete('users', ['id' => 42], 'id = :id');
$stmt->query();
```

## JOINs

```php
$stmt->from(function(TableJoin $tj) {
    $tj->from('users', 'u')
       ->innerJoin('orders', 'o', 'u.id = o.user_id')
       ->leftJoin('addresses', 'a', 'u.id = a.user_id');
});
```

## WhereSyntax Operators

The `WhereSyntax` class provides a rich set of comparison and logical operators for building complex WHERE clauses. You can use it via a closure or a compact string shorthand.

### Comparison Operators

| Operator | SQL Equivalent | Example Expression |
| --- | --- | --- |
| `=` | `column = value` | `$ws->expr('status', '=', ':status')` |
| `!=` | `column != value` | `$ws->expr('role', '!=', ':role')` |
| `>` | `column > value` | `$ws->expr('age', '>', ':min_age')` |
| `>=` | `column >= value` | `$ws->expr('score', '>=', ':threshold')` |
| `<` | `column < value` | `$ws->expr('price', '<', ':max_price')` |
| `<=` | `column <= value` | `$ws->expr('qty', '<=', ':limit')` |

### Pattern & Set Operators

| Operator | SQL Equivalent | Description |
| --- | --- | --- |
| `|=` | `IN(...)` | Value is in a set of values |
| `*=` | `LIKE %x%` | Contains — matches anywhere in the string |
| `^=` | `LIKE %x` | Ends with — matches suffix |
| `$=` | `LIKE x%` | Starts with — matches prefix |
| `#=` | `REGEXP` | Regular expression match |

### JSON Operators

| Operator | SQL Equivalent | Description |
| --- | --- | --- |
| `@=` | JSON key exists | Check if a JSON key exists in the column |
| `:=` | JSON path | Extract and compare a value at a JSON path |
| `~=` | JSON contains | Check if JSON column contains a value |
| `&=` | JSON deep contains | Deep containment check within JSON structures |

### Range Operators

| Operator | SQL Equivalent | Description |
| --- | --- | --- |
| `><` | `BETWEEN min AND max` | Value is within range (inclusive) |
| `<>` | `NOT BETWEEN min AND max` | Value is outside range |

### Logical Combinators

| Symbol | SQL Equivalent | Description |
| --- | --- | --- |
| `,` | `AND` | Both conditions must be true |
| `|` | `OR` | Either condition can be true |
| `!` | `NOT` | Negate the condition |
| `()` | Grouping | Group sub-expressions for precedence control |

### WhereSyntax Closure Example

Use a closure with `WhereSyntax` for full programmatic control over WHERE conditions:

```php
use Razy\Database\Statement\WhereSyntax;

$stmt->where(function(WhereSyntax $ws) {
    // Simple equality
    $ws->expr('status', '=', ':status');

    // AND with pattern match
    $ws->also()->expr('name', '*=', ':search');

    // OR group
    $ws->either(function(WhereSyntax $sub) {
        $sub->expr('role', '=', ':role');
        $sub->also()->expr('is_admin', '=', ':admin');
    });

    // BETWEEN range
    $ws->also()->expr('created_at', '><', [':start', ':end']);

    // JSON contains
    $ws->also()->expr('metadata', '~=', ':tag');
});
```

### String Shorthand Syntax

For simpler conditions, use the compact string format. Commas are `AND`, pipes are `OR`:

```php
// AND: status = :s AND role = :r
$stmt->where('status=:s,role=:r');

// Mixed AND / OR: status = :s AND (role = :r OR admin = :a)
$stmt->where('status=:s,(role=:r|admin=:a)');

// LIKE contains
$stmt->where('name*=:search');

// IN set
$stmt->where('category|=:cats');

// NOT equals
$stmt->where('!status=:excluded');
```

> **ℹ️ Note:** String shorthand is ideal for straightforward filters. Use closures when you need nested groups, dynamic conditions, or complex logic trees.

## TableJoinSyntax

The `TableJoinSyntax` provides shorthand operators for specifying join types and conditions in the `from()` clause. You can use either a closure-based API or a compact string syntax.

### Join Type Operators

| Operator | Join Type | SQL Equivalent |
| --- | --- | --- |
| `-` | Inner Join | `INNER JOIN` |
| `<` | Left Join | `LEFT JOIN` |
| `>` | Right Join | `RIGHT JOIN` |
| `<<` | Left Outer Join | `LEFT OUTER JOIN` |
| `>>` | Right Outer Join | `RIGHT OUTER JOIN` |
| `*` | Cross Join | `CROSS JOIN` |
| `+` | Sub-query Join | Join against a sub-query result |

### Condition Formats

| Format | Description | Example |
| --- | --- | --- |
| `[col1,col2]` | ON condition — join on matching columns | `[u.id,o.user_id]` |
| `[?whereSyntax]` | ON with WhereSyntax expression | `[?u.id=o.user_id,o.active=:active]` |
| `[:col1]` | USING — join using a shared column name | `[:user_id]` |
| `[alias:col1]` | Aliased USING condition | `[orders:user_id]` |

### Closure-Based Join

```php
use Razy\Database\Statement\TableJoinSyntax;

$stmt->from(function(TableJoinSyntax $tj) {
    // Primary table
    $tj->from('users', 'u');

    // Inner join on matching columns
    $tj->innerJoin('orders', 'o', 'u.id = o.user_id');

    // Left join
    $tj->leftJoin('profiles', 'p', 'u.id = p.user_id');

    // Right join
    $tj->rightJoin('departments', 'd', 'u.dept_id = d.id');

    // Cross join (no condition)
    $tj->crossJoin('settings', 's');
});
```

### String Shorthand Join

Join syntax can also be written as a compact string. The format is `table(alias)<operator>[condition]`:

```php
// Inner join with ON condition
$stmt->from('users(u)-orders(o)[u.id,o.user_id]');

// Left join with USING
$stmt->from('users(u)<profiles(p)[:user_id]');

// Right join with WhereSyntax condition
$stmt->from('users(u)>departments(d)[?u.dept_id=d.id]');

// Left outer join
$stmt->from('users(u)<<audit_log(al)[u.id,al.user_id]');

// Cross join (no condition)
$stmt->from('products(p)*categories(c)');

// Chain multiple joins
$stmt->from('users(u)-orders(o)[u.id,o.user_id]<addresses(a)[u.id,a.user_id]');
```

> **⚠️ Warning:** When using the string shorthand, the first table is always the primary (FROM) table. Each subsequent `<operator>` adds a join.

## Update Syntax Shorthand

The `update()` method accepts an array of shorthand expressions for concise column mutations. These operators let you increment, decrement, or perform arithmetic on columns without writing full SQL.

### Shorthand Operators

| Syntax | SQL Equivalent | Description |
| --- | --- | --- |
| `column` | `SET column = :column` | Bind column to a named parameter |
| `column++` | `SET column = column + 1` | Increment by 1 |
| `column--` | `SET column = column - 1` | Decrement by 1 |
| `column=value` | `SET column = value` | Set to a literal or parameter value |
| `column+=value` | `SET column = column + value` | Add value to column |
| `column-=value` | `SET column = column - value` | Subtract value from column |
| `column*=value` | `SET column = column * value` | Multiply column by value |
| `column&=value` | `SET column = column & value` | Bitwise AND with value |

### Usage Examples

```php
// Simple parameter binding
$db->update('users', [
    'name',         // SET name = :name
    'email',        // SET email = :email
])->where('id=:id')
  ->query(['name' => 'Alice', 'email' => 'alice@example.com', 'id' => 1]);

// Increment / Decrement
$db->update('products', [
    'view_count++',     // SET view_count = view_count + 1
    'stock--',           // SET stock = stock - 1
])->where('id=:id')
  ->query(['id' => 99]);

// Arithmetic operators
$db->update('accounts', [
    'balance+=:amount',     // SET balance = balance + :amount
    'points-=:cost',        // SET points = points - :cost
    'multiplier*=:factor',  // SET multiplier = multiplier * :factor
])->where('user_id=:uid')
  ->query(['amount' => 50.00, 'cost' => 10, 'factor' => 1.5, 'uid' => 7]);

// Literal value assignment
$db->update('sessions', [
    'last_active=NOW()',   // SET last_active = NOW()
    'is_online=1',          // SET is_online = 1
])->where('token=:token')
  ->query(['token' => 'abc123']);

// Bitwise AND
$db->update('permissions', [
    'flags&=:mask',         // SET flags = flags & :mask
])->where('user_id=:uid')
  ->query(['mask' => 0xFF00, 'uid' => 3]);
```

> **ℹ️ Note:** The shorthand `column` (without any operator) auto-binds to `:column` as a named parameter. This is the most common usage for simple SET clauses.

## Lazy Fetch Methods

| Method | Return | Description |
| --- | --- | --- |
| `lazy()` | `mixed` | Execute & return first row |
| `lazyGroup($params, $col, $stackable, $stackCol)` | `array` | Group results by column |
| `lazyKeyValuePair($keyCol, $valueCol)` | `array` | Return key→value map |
| `query()` | `Query` | Full result set (iterable) |

## Table & Column Helpers

Define or alter tables programmatically:

```php
use Razy\Database\Table;

$table = new Table('users');
$table->addColumn('id:auto_id');
$table->addColumn('name:text(100)');
$table->addColumn('email:text(255)|unique');
$table->addColumn('is_active:bool|nullable');
$table->addColumn('balance:decimal(10,2)|default(0.00)');

// Generate CREATE TABLE SQL
$sql = $table->getSyntax();

// ALTER operations
$table->alterAddColumn('phone:text(20)|nullable', 'email');
$alterSql = $table->alter();
```

## Column Type Aliases

| Alias | SQL Type |
| --- | --- |
| `auto_id` / `auto` | INT AUTO\_INCREMENT PRIMARY KEY |
| `text` | VARCHAR |
| `full_text` | TEXT |
| `long_text` | LONGTEXT |
| `int` | INT |
| `bool` | TINYINT(1) |
| `decimal` / `money` | DECIMAL |
| `float` / `real` / `double` | FLOAT / DOUBLE |
| `timestamp` | TIMESTAMP |
| `datetime` | DATETIME |
| `date` | DATE |
| `json` | JSON |

## Statement Builder API

| Method | Description |
| --- | --- |
| `select(string $columns)` | Set SELECT columns (comma-separated string) |
| `from(string|callable $syntax)` | Set FROM (string or TableJoinSyntax closure) |
| `where(string|callable $syntax)` | Set WHERE clause (string or WhereSyntax closure) |
| `group(string $syntax)` | GROUP BY columns |
| `order(string $syntax)` | ORDER BY with <ASC / >DESC |
| `limit(int $pos, int $len)` | LIMIT / OFFSET |
| `assign(array $params)` | Bind named parameters |
| `setParser(callable $fn)` | Row-transform callback |
| `collect(string|array $cols)` | Collect column values across results |
| `getSyntax()` | Return raw generated SQL |

[[Cross-Module-API|← PreviousCross-Module API]]
[[Collection|Next →Collection]]
