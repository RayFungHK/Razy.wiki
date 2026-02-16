# Testing

Razy uses **PHPUnit 10.5** for testing with **238+ test cases** and **82%+ code coverage**. The framework follows **PSR-12** coding standards enforced by PHP CS Fixer.

## Running Tests

```bash
# Run all tests
vendor/bin/phpunit

# Run a specific test class
vendor/bin/phpunit tests/CollectionTest.php

# Run with coverage report (HTML)
vendor/bin/phpunit --coverage-html coverage/

# Filter specific test method
vendor/bin/phpunit --filter testSelectQuery
```

## Test Suite Files

| File | Tests | Covers |
| --- | --- | --- |
| `CollectionTest.php` | Collection & Processor | Selector, filtering, serialisation |
| `ConfigurationTest.php` | Configuration | Dot-path access, YAML loading |
| `CryptTest.php` | Crypt | Encryption, signing, random tokens |
| `HashMapTest.php` | HashMap | Lazy-load closures, commit, rollback |
| `RouteTest.php` | Route | Pattern matching, regex routes |
| `StatementTest.php` | Statement builder | SELECT, INSERT, UPDATE, DELETE, JOINs |
| `TableHelperTest.php` | Table & Column | Schema DDL, ALTER, config syntax |
| `TemplateTest.php` | Template engine | Blocks, modifiers, functions, rendering |
| `YAMLTest.php` | YAML parser | Parse, encode, decode, edge cases |

## PHPUnit Configuration

The project's `phpunit.xml` is in the root directory:

```
<?xml version="1.0" encoding="UTF-8"?>
<phpunit
    bootstrap="tests/bootstrap.php"
    colors="true"
    stopOnFailure="false">
  <testsuites>
    <testsuite name="Razy Tests">
      <directory>tests</directory>
    </testsuite>
  </testsuites>
  <source>
    <include>
      <directory>src/library</directory>
    </include>
  </source>
</phpunit>
```

## Writing Tests

```php
namespace Tests;

use PHPUnit\Framework\TestCase;
use Razy\Collection;

class CollectionTest extends TestCase
{
    public function testSelectorAccess(): void
    {
        $data = new Collection([
            'users' => [
                ['name' => 'Alice'],
            ],
        ]);

        $result = $data('users.0.name');
        $this->assertEquals('Alice', $result);
    }
}
```

## Coding Standards

```bash
# Run PHP CS Fixer (PSR-12)
vendor/bin/php-cs-fixer fix src/ --rules=@PSR12

# Dry-run to check without changing files
vendor/bin/php-cs-fixer fix src/ --rules=@PSR12 --dry-run
```

## Module Validation

```bash
# Validate module structure
php Razy.phar validate

# Checks:
# - module.php returns valid ModuleInfo
# - package.php matches expected schema
# - Controller class exists and extends correctly
# - Route configurations are valid
```

[[CLI-Commands|← PreviousCLI & Terminal]]
[[API-Reference|Next →API Reference]]
