# Module database changes

A module that needs its own tables, or new columns in shop tables, ships **database
migrations**. They are Doctrine Migrations classes that the shop's migration wrapper finds and
runs together with the migrations of the shop. Every module has its own migration suite and its
own version table, so modules never see each other's migrations.

## Files

```text
acme/hello/
└── migration/
    ├── migrations.yml
    └── data/
        └── Version20261201120000.php
```

`migration/migrations.yml` describes the suite (real example: the PayPal module):

```yaml
name: Acme Hello Migrations
migrations_namespace: Acme\Hello\Migrations
table_name: oxmigrations_acme_hello
migrations_directory: data
```

| Key | Meaning |
|---|---|
| `name` | Name of the suite |
| `migrations_namespace` | Namespace of the migration classes |
| `table_name` | Table in which the module stores its executed versions. Use a unique name, `oxmigrations_<module id>` |
| `migrations_directory` | Directory of the migration classes, relative to `migrations.yml` |

The classes in `data/` are loaded by Doctrine from the directory; they do not need an entry in
the `autoload` of the module's `composer.json`.

A migration:

```php
<?php

declare(strict_types=1);

namespace Acme\Hello\Migrations;

use Doctrine\DBAL\Schema\Schema;
use Doctrine\Migrations\AbstractMigration;

final class Version20261201120000 extends AbstractMigration
{
    public function up(Schema $schema): void
    {
        $table = $schema->createTable('acme_hello_greeting');
        $table->addColumn('OXID', 'string', ['length' => 32, 'notnull' => true]);
        $table->addColumn('GREETING', 'string', ['length' => 255, 'notnull' => true, 'default' => '']);
        $table->setPrimaryKey(['OXID']);
    }

    public function down(Schema $schema): void
    {
    }
}
```

Rules:

- The class name is `Version<yyyymmddhhmmss>`. A new version must be later than the ones before.
- Migrations must be **idempotent in effect**: check with `$schema->hasTable()` and
  `$table->hasColumn()` before you create or change something. A shop can reach your migration
  through several paths (activation, `composer update`, `shop:update`).
- A migration that touches a table with `enum` columns (for example `oxarticles`) needs the type
  mapping in its constructor:

  ```php
  public function __construct($version)
  {
      parent::__construct($version);
      $this->platform->registerDoctrineTypeMapping('enum', 'string');
  }
  ```

- Do not use `ENCODE()` or `DECODE()` in SQL; MySQL 8 does not have them.
- If you add columns to a table that the shop reads through views (`oxarticles`, `oxcategories`,
  ...), regenerate the views afterwards (see below).

## Running migrations

```bash
vendor/bin/oe-eshop-db_migrate migrations:migrate                 # the shop, the project and all modules
vendor/bin/oe-eshop-db_migrate migrations:migrate acme_hello      # only one module suite
vendor/bin/oe-eshop-db_migrate migrations:status acme_hello
vendor/bin/oe-eshop-db_migrate migrations:generate acme_hello     # a new, empty migration class
vendor/bin/oe-eshop-db_views_generate                             # recreate the database views
```

The second argument is the suite: `CE` for the shop's own migrations, `PR` for the project's
migrations, or a module id. The wrapper finds the module through the project configuration, so
the module has to be installed (its configuration stored), not activated.

The shop runs migrations in these places:

- `composer update` runs `MigrationsRunner` (a `post-update-cmd` script of the shop). It migrates
  and regenerates the views when a shop is set up and the database is reachable, and skips safely
  otherwise.
- `php o3 shop:update` runs migrations and the views generator after `composer update`.
- A module can run its own migrations when it is activated, with the `onActivate` event of
  `metadata.php`. This is the pattern of the PayPal module:

```php
use OxidEsales\DoctrineMigrationWrapper\MigrationsBuilder;
use Symfony\Component\Console\Output\BufferedOutput;

class Events
{
    public static function onActivate(): void
    {
        $migrations = (new MigrationsBuilder())->build();
        $migrations->setOutput(new BufferedOutput());

        if ($migrations->execute('migrations:up-to-date', 'acme_hello')) {
            $migrations->execute('migrations:migrate', 'acme_hello');
        }
    }
}
```

In the second case the migration also runs on a shop where nobody called the migration command.
Migrations that are already executed are skipped, so running the same suite twice is safe.

## Querying the database

Use the Doctrine DBAL query builder in new module code; never build SQL by string
concatenation:

```php
use OxidEsales\EshopCommunity\Internal\Framework\Database\QueryBuilderFactoryInterface;

$queryBuilder = $queryBuilderFactory->create();   // injected QueryBuilderFactoryInterface
$queryBuilder
    ->select('GREETING')
    ->from('acme_hello_greeting')
    ->where('OXID = :id')
    ->setParameter('id', $id);
$greeting = $queryBuilder->execute()->fetchOne();
```

The shop uses Doctrine DBAL 2.13. Models of the shop (`oxNew(Article::class)->load($id)`) remain the
way to read and write shop entities.

## Removing data

A module's tables stay when the module is deactivated or removed with Composer. A module
that must clean up does so in the `onDeactivate` event, and only if the shop owner asked for
it: deactivation is also used to switch a module off temporarily.
