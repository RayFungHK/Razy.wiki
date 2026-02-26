# Database



Razy provides a multi-driver database abstraction supporting **MySQL**, **PostgreSQL**, and **SQLite**. The fluent `Statement` query builder generates safe, parameterised SQL for all CRUD operations. Advanced features include a powerful `WhereSyntax` for complex conditions, `TableJoinSyntax` for flexible joins, shorthand update operators for concise column mutations, and a Strategy-pattern architecture with dedicated syntax builders for each SQL statement type.



## Architecture



The database subsystem is split into focused components:



| Class | Responsibility |

| --- | --- |

| `Database` | Connection management, driver registration, named instances |

| `Statement` | Fluent SQL statement building (select/where/join/etc.) |

| `StatementExecutor` | Query execution, parameter binding (separated from building) |

| `LazyResultSet` | Lazy-loading result processing (lazy, lazyGroup, lazyKeyValuePair) |

| `SelectSyntaxBuilder` | SELECT SQL generation (Strategy Pattern) |

| `InsertSyntaxBuilder` | INSERT/REPLACE SQL generation |

| `UpdateSyntaxBuilder` | UPDATE SQL generation |

| `DeleteSyntaxBuilder` | DELETE SQL generation |



```

Statement (builds SQL)

    →?→ execute() →delegates to StatementExecutor

                        →?→ lazy() →returns LazyResultSet

```



## Error Handling



Database operations throw semantic exceptions:



| Exception | When |

| --- | --- |

| `ConnectionException` | Database connection failures (extends `DatabaseException`) |

| `QueryException` | SQL execution or building errors (extends `DatabaseException`) |

| `DatabaseException` | Base database error class |



```php

use Razy\Exception\ConnectionException;

use Razy\Exception\QueryException;



try {

    $db->connectWithDriver(Database::DRIVER_MYSQL, $config);

} catch (ConnectionException $e) {

    // Handle connection failure

}



try {

    $stmt->query();

} catch (QueryException $e) {

    // Handle query error

}

```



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



> **📝 Note:** **Driver Constants:** `Database::DRIVER_MYSQL`, `Database::DRIVER_PGSQL`, `Database::DRIVER_SQLITE`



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



> **📝 Note:** String shorthand is ideal for straightforward filters. Use closures when you need nested groups, dynamic conditions, or complex logic trees.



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



> **📝 Note:** The shorthand `column` (without any operator) auto-binds to `:column` as a named parameter. This is the most common usage for simple SET clauses.



## Lazy Fetch Methods



These methods are provided by `LazyResultSet`, accessed through the `Statement` API:



| Method | Return | Description |

| --- | --- | --- |

| `lazy()` | `mixed` | Execute & return first row |

| `lazyGroup($params, $col, $stackable, $stackCol)` | `array` | Group results by column |

| `lazyKeyValuePair($keyCol, $valueCol)` | `array` | Return key→value map |

| `query()` | `Query` | Full result set (iterable) |

| `collect(string\|array $cols)` | `array` | Collect column values across results |

| `setParser(callable $fn)` | `Statement` | Set row-transform callback |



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



---



## Database Drivers



Razy ships with three database drivers that extend the abstract `Driver` class. Each driver normalises SQL dialect differences (identifier quoting, LIMIT syntax, auto-increment, upsert, string concatenation) so your application code stays portable.



### Supported Drivers



| Driver | DSN Prefix | Identifier Quote | Notes |

| --- | --- | --- | --- |

| `MySQLDriver` | `mysql:` | `` ` `` (backtick) | InnoDB default, `ON DUPLICATE KEY UPDATE` upsert |

| `PostgreSQLDriver` | `pgsql:` | `"` (double-quote) | `ON CONFLICT ... DO UPDATE` upsert |

| `SQLiteDriver` | `sqlite:` | `"` (double-quote) | File-based, `ON CONFLICT ... DO UPDATE` upsert |



### Connecting



```php

use Razy\Database;



// MySQL

$db = new Database('mysql:host=127.0.0.1;dbname=app;charset=utf8mb4', 'root', 'secret');



// PostgreSQL

$db = new Database('pgsql:host=127.0.0.1;dbname=app', 'postgres', 'secret');



// SQLite (file)

$db = new Database('sqlite:/var/data/app.db');



// SQLite (in-memory, useful for testing)

$db = new Database('sqlite::memory:');

```



### Driver Methods



Each driver implements these abstract methods:



```php

// Quote an identifier (table or column name)

$driver->quoteIdentifier('user');

// MySQL:      `user`

// PostgreSQL: "user"

// SQLite:     "user"



// LIMIT/OFFSET syntax

$driver->getLimitSyntax(10, 20);

// MySQL:      'LIMIT 20, 10'

// PostgreSQL: 'LIMIT 10 OFFSET 20'

// SQLite:     'LIMIT 10 OFFSET 20'



// Auto-increment column definition

$driver->getAutoIncrementSyntax();

// MySQL:      'AUTO_INCREMENT'

// PostgreSQL: '' (uses SERIAL type)

// SQLite:     'AUTOINCREMENT'



// Upsert SQL generation

$driver->getUpsertSyntax('users', ['email'], ['name', 'updated_at']);

// MySQL:      'INSERT INTO `users` ... ON DUPLICATE KEY UPDATE ...'

// PostgreSQL: 'INSERT INTO "users" ... ON CONFLICT ("email") DO UPDATE SET ...'



// String concatenation

$driver->getConcatSyntax(['first_name', "' '", 'last_name']);

// MySQL:      "CONCAT(first_name, ' ', last_name)"

// PostgreSQL: "first_name || ' ' || last_name"

// SQLite:     "first_name || ' ' || last_name"

```



---



## Transactions



Razy supports nested transactions using **savepoints**. Each nested `begin()` creates a savepoint named `razy_sp_N` (where N is the nesting level).



### Basic Usage



```php

$db->begin();



try {

    $db->exec("INSERT INTO users (name) VALUES ('Alice')");

    $db->exec("INSERT INTO profiles (user_id, bio) VALUES (LAST_INSERT_ID(), 'Hello')");

    $db->commit();

} catch (\Throwable $e) {

    $db->rollback();

    throw $e;

}

```



### Closure-Based Transaction



```php

$result = $db->run(function (Database $db) {

    $db->exec("INSERT INTO orders (user_id, total) VALUES (1, 99.99)");

    $orderId = $db->lastInsertId();

    

    $db->exec("INSERT INTO order_items (order_id, product_id) VALUES ({$orderId}, 42)");

    

    return $orderId;

});

// Auto commits on success, auto rolls back on exception

```



### Nested Transactions



```php

$db->begin();  // START TRANSACTION

// level = 1



    $db->begin();  // SAVEPOINT razy_sp_2

    // level = 2

    

        $db->begin();  // SAVEPOINT razy_sp_3

        // level = 3

        $db->rollback();  // ROLLBACK TO SAVEPOINT razy_sp_3

    

    $db->commit();  // RELEASE SAVEPOINT razy_sp_2



$db->commit();  // COMMIT

```



### Transaction State



```php

$db->active();  // bool → is a transaction active?

$db->level();   // int  → current nesting level (0 = no transaction)

```



---



## Migration System



The migration system manages database schema changes with version tracking. Each migration is a PHP class with `up()` and `down()` methods.



### Creating a Migration



Files follow the naming convention `YYYY_MM_DD_HHMMSS_Name.php`:



```php

// migrations/2025_01_15_120000_CreateUsersTable.php



use Razy\Database\Migration;

use Razy\Database\SchemaBuilder;



class CreateUsersTable extends Migration

{

    public function up(SchemaBuilder $schema): void

    {

        $schema->create('users', function (Table $table) {

            $table->id();

            $table->string('name', 100);

            $table->string('email', 255)->unique();

            $table->string('password', 255);

            $table->boolean('is_active')->default(true);

            $table->json('metadata')->nullable();

            $table->timestamps();

        });

    }



    public function down(SchemaBuilder $schema): void

    {

        $schema->drop('users');

    }

}

```



### MigrationManager



```php

use Razy\Database\MigrationManager;



$manager = new MigrationManager($database);



// Add migration directory

$manager->addPath(__DIR__ . '/migrations');



// Discover migration files

$manager->discover();



// Run pending migrations

$manager->migrate();



// Rollback last batch

$manager->rollback();



// Rollback all migrations

$manager->reset();



// Get migration status

$status = $manager->getStatus();

/*

[

    ['migration' => '2025_01_15_120000_CreateUsersTable', 'ran' => true, 'batch' => 1],

    ['migration' => '2025_01_16_090000_AddRoleColumn',   'ran' => true, 'batch' => 1],

    ['migration' => '2025_01_17_140000_CreatePostsTable', 'ran' => false, 'batch' => null],

]

*/



// Get specific lists

$applied = $manager->getApplied();  // already ran

$pending = $manager->getPending();  // not yet ran

```



The manager tracks applied migrations in a **`razy_migrations`** table, created automatically on first use.



---



## SchemaBuilder



The `SchemaBuilder` provides a fluent API for DDL operations.



### Creating Tables



```php

$schema->create('posts', function (Table $table) {

    $table->id();                                    // BIGINT AUTO_INCREMENT PRIMARY KEY

    $table->string('title', 200);                    // VARCHAR(200) NOT NULL

    $table->text('body');                             // TEXT NOT NULL

    $table->string('slug', 200)->unique();            // VARCHAR(200) UNIQUE

    $table->integer('author_id')->unsigned();         // INT UNSIGNED NOT NULL

    $table->integer('view_count')->default(0);        // INT DEFAULT 0

    $table->boolean('is_published')->default(false);  // BOOLEAN DEFAULT FALSE

    $table->json('tags')->nullable();                 // JSON NULL

    $table->decimal('price', 10, 2)->nullable();      // DECIMAL(10,2) NULL

    $table->timestamp('published_at')->nullable();    // TIMESTAMP NULL

    $table->timestamps();                             // created_at, updated_at

    $table->softDeletes();                            // deleted_at TIMESTAMP NULL

    

    // Index

    $table->index('author_id');

    

    // Foreign key

    $table->foreign('author_id')

          ->references('id')

          ->on('users')

          ->onDelete('CASCADE');

});

```



### Modifying Tables



```php

$schema->table('users', function (Table $table) {

    $table->string('phone', 20)->nullable()->after('email');

    $table->dropColumn('legacy_field');

    $table->renameColumn('name', 'full_name');

    $table->index('phone');

});

```



### Dropping Tables



```php

$schema->drop('temp_data');

$schema->dropIfExists('temp_data');

```



### Renaming Tables



```php

$schema->rename('posts', 'articles');

```



### Checking Existence



```php

if ($schema->hasTable('users')) {

    // table exists

}

```



### Raw SQL



```php

$schema->raw('CREATE INDEX idx_email ON users (email)');

```



### Column Types



| Method | SQL Type |

| --- | --- |

| `id()` | BIGINT AUTO_INCREMENT PRIMARY KEY |

| `integer(name)` | INT |

| `bigInteger(name)` | BIGINT |

| `tinyInteger(name)` | TINYINT |

| `smallInteger(name)` | SMALLINT |

| `float(name)` | FLOAT |

| `double(name)` | DOUBLE |

| `decimal(name, precision, scale)` | DECIMAL(p,s) |

| `boolean(name)` | BOOLEAN / TINYINT(1) |

| `string(name, length)` | VARCHAR(length) |

| `text(name)` | TEXT |

| `longText(name)` | LONGTEXT |

| `binary(name)` | BLOB |

| `json(name)` | JSON |

| `date(name)` | DATE |

| `datetime(name)` | DATETIME |

| `timestamp(name)` | TIMESTAMP |

| `timestamps()` | created_at + updated_at |

| `softDeletes()` | deleted_at TIMESTAMP NULL |

| `enum(name, values)` | ENUM(...) |



### Column Modifiers



| Modifier | Description |

| --- | --- |

| `->nullable()` | Allow NULL |

| `->default($val)` | Default value |

| `->unsigned()` | Unsigned integer |

| `->unique()` | UNIQUE constraint |

| `->primary()` | PRIMARY KEY |

| `->index()` | Create index |

| `->after($col)` | Position after column (MySQL) |

| `->comment($text)` | Column comment |



---



## StatementPool



`StatementPool` provides an LRU (Least Recently Used) cache of prepared PDO statements, avoiding re-preparation of frequently used queries.



```php

// Typically managed internally by the Database class

$pool = new StatementPool($pdo, maxSize: 100);



// Get or prepare a statement

$stmt = $pool->getOrPrepare('SELECT * FROM users WHERE id = :id');

$stmt->execute([':id' => 42]);



// Clear all cached statements

$pool->clear();

```



The `Database` class uses `StatementPool` automatically. You rarely interact with it directly, but you can configure the pool size when constructing the database connection.



---



## LazyResultSet



`LazyResultSet` provides memory-efficient iteration over large result sets using a generator. Rows are fetched one at a time from the database cursor.



```php

$lazy = $db->lazy('SELECT * FROM large_table');



// Iterate without loading all rows into memory

foreach ($lazy as $row) {

    processRow($row);

}



// Fetch modes

$lazy = $db->lazy('SELECT * FROM users');

$lazy->asAssoc();    // PDO::FETCH_ASSOC (default)

$lazy->asObject();   // PDO::FETCH_OBJ

$lazy->asClass(User::class);  // PDO::FETCH_CLASS



// Collect specific column(s)

$emails = $db->lazy('SELECT email FROM users')->collect('email');



// First result only

$user = $db->lazy('SELECT * FROM users WHERE id = 1')->first();

```



---



## FetchMode



Control how query results are returned:



```php

use Razy\Database\FetchMode;



// Array (default)

$rows = $db->query('SELECT * FROM users', fetchMode: FetchMode::ASSOC);



// Object

$rows = $db->query('SELECT * FROM users', fetchMode: FetchMode::OBJECT);



// Class mapping

$rows = $db->query('SELECT * FROM users', fetchMode: FetchMode::CLASS, className: User::class);

```



| Constant | PDO Equivalent | Returns |

| --- | --- | --- |

| `FetchMode::ASSOC` | `PDO::FETCH_ASSOC` | Associative array |

| `FetchMode::OBJECT` | `PDO::FETCH_OBJ` | `stdClass` |

| `FetchMode::CLASS` | `PDO::FETCH_CLASS` | Custom class instances |

| `FetchMode::NUMERIC` | `PDO::FETCH_NUM` | Numeric-indexed array |

| `FetchMode::BOTH` | `PDO::FETCH_BOTH` | Assoc + numeric |



---



## Common Mistakes



| Problem | Cause | Fix |

| --- | --- | --- |

| `query()` returns empty | Forgot to call `prepare()` before `execute()` | Use `query()` for direct SQL, or chain `prepare()->execute()` |

| ORDER BY ignored | `order()` called after `query()` finished | Chain `order()` on the `Statement` before `execute()` |

| SELECT * performance | Not specifying columns | Use `select('col1', 'col2')` to limit fetched fields |

| Wrong sort direction | Passing `'DSC'` instead of `'DESC'` | Use `'ASC'` or `'DESC'` (standard SQL keywords) |

| Transaction not committed | Exception thrown inside transaction block | Wrap in try/catch; call `commit()` or `rollBack()` explicitly |

| Placeholder mismatch | Named and positional placeholders mixed | Use only named (`:name`) OR only positional (`?`), never both |



## Decision Guide — Statement vs ORM



| Scenario | Use | Why |

| --- | --- | --- |

| Complex JOINs / sub-queries | `Statement` (raw SQL) | Full SQL control, no abstraction overhead |

| CRUD on a single table | ORM `Model` | Automatic mapping, events, casting, relationships |

| Bulk INSERT / UPDATE | `Statement` | ORM processes one row at a time |

| Need relationships & eager-loading | ORM `ModelQuery` | `with()` handles N+1 automatically |

| Reporting / aggregates | `Statement` | `GROUP BY`, `HAVING`, window functions |

| Need soft-deletes & timestamps | ORM `Model` | Built-in trait support |



[[← Previous: Cross-Module API|Cross-Module-API]]

[[Collection|Next: Collection →]]

