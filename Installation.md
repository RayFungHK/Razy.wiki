# Installation



## Requirements



| Requirement | Version |

| --- | --- |

| PHP | 8.2 or higher |

| ext-zip | Required |

| ext-curl | Required |

| ext-json | Required |

| Composer | Latest recommended |



## Install via Composer



```bash

composer require rayfunghk/razy

```



## Build the Environment



After installing, use the Razy CLI to build the working environment:



```bash

# Build Razy environment (creates required directories)

php Razy.phar build



# Initialize a new distributor

php Razy.phar init dist mysite



# Generate .htaccess rewrite rules (Apache/Nginx)

php Razy.phar rewrite mysite

```



> **📝 Note:** Always run `php Razy.phar rewrite` after creating a new distributor, adding/removing sites, domains, or aliases.



## Directory Structure



After building, your project will have this structure:



```

→?→ Razy.phar              # Framework binary

→?→ config.inc.php         # Global configuration

→?→ sites.inc.php          # Domain →distributor mapping

→?→ index.php              # Web entry point

→?→ .htaccess              # Apache rewrite rules

→?→ shared/

→  →?→ module/            # Cross-distributor modules

→?→ sites/

→  →?→ mysite/            # Your distributor

→      →?→ dist.php       # Distributor config

→      →?→ vendor/        # Modules

→          →?→ module/

→              →?→ module.php

→              →?→ default/

→                  →?→ package.php

→                  →?→ controller/

→?→ data/                  # Global data storage

```



## Site Configuration



Map domains to distributors in `sites.inc.php`:



```php

return [

    'domains' => [

        'localhost' => [

            '/mysite' => 'mysite',

            '/dev'    => 'mysite@dev',     // Tag version

        ],

        'example.com' => [

            '/' => 'production',

        ],

    ],

];

```



## Distributor Configuration



Each distributor has a `dist.php` controlling modules and behavior:



```php

return [

    'dist'             => 'mysite',

    'global_module'    => true,

    'autoload_shared'  => true,

    'greedy'           => false,

    'modules' => [

        '*' => [

            'vendor/my_module' => 'default',

        ],

        'dev' => [

            'vendor/my_module' => '0.1.0',

        ],

    ],

];

```



## Interactive Shell



Test your distributor without configuring `sites.inc.php`:



```bash

# Start interactive shell

php Razy.phar runapp mysite



# With a specific tag

php Razy.phar runapp mysite@dev

```



Inside the shell you can run routes, list modules, call APIs, and more.



## GitHub Module Installer



```bash

# Install from GitHub (main branch)

php Razy.phar install owner/repo



# Install specific branch

php Razy.phar install owner/repo@develop



# Install latest release

php Razy.phar install owner/repo --release



# Install from private repository

php Razy.phar install owner/private --token=ghp_yourtoken

```



## Quick Start: Hello World Module



After setting up, create a minimal module to verify everything works:



```php

// sites/mysite/myteam/hello/module.php

return [

    'module_code' => 'myteam/hello',

    'name'        => 'Hello World',

    'author'      => 'My Team',

    'description' => 'A minimal hello world module',

    'version'     => '1.0.0',

];

```



```php

// sites/mysite/myteam/hello/default/package.php

return [

    'module_code' => 'myteam/hello',

    'author'      => 'My Team',

    'description' => 'Hello World module',

    'version'     => '1.0.0',

];

```



```php

// sites/mysite/myteam/hello/default/controller/hello.php

use Razy\Controller;

use Razy\Agent;



return new class extends Controller {

    protected function __onInit(Agent $agent): bool

    {

        // Register the root route

        $agent->addRoute('/', 'index');

        return true;

    }

};

```



```php

// sites/mysite/myteam/hello/default/controller/hello.index.php

return function () {

    echo '<h1>Hello, Razy!</h1>';

    echo '<p>Your module is working.</p>';

};

```



```bash

# Test with the interactive shell

php Razy.phar runapp mysite

# Then visit the route or type: route /

```



---



## Troubleshooting



| Symptom | Cause | Solution |

| --- | --- | --- |

| `Class 'Razy\...' not found` | Composer autoloader not loaded | Run `composer dump-autoload` and ensure `require 'vendor/autoload.php'` is present |

| `php Razy.phar` shows no output | PHP CLI version < 8.2 | Run `php -v` to verify; install PHP 8.2+ |

| `ext-zip is missing` | Required extension not enabled | Uncomment `extension=zip` in `php.ini` and restart PHP |

| White page after `build` | `index.php` or `.htaccess` not generated | Re-run `php Razy.phar rewrite <dist>` |

| Route returns 404 | Domain not mapped in `sites.inc.php` | Add a matching domain — distributor entry |

| Module not loaded | `module_code` mismatch or missing `dist.php` entry | Ensure `module.php` code matches the folder path and `dist.php` lists it |

| Permission denied on `data/` | Web server user lacks write access | Run `chmod -R 775 data/` or adjust ownership |

| `composer require` hangs | Network / proxy issue | Try `composer config --global repo.packagist composer https://packagist.org` or set `HTTP_PROXY` |



> **Tip:** Run `php Razy.phar doctor` (if available) to diagnose common environment issues automatically.



[[← Previous Introduction|Home]] [[Next →  Architecture|Architecture]]

