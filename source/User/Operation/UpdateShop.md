# Update the shop with shop:update

:::{note}
Available from 2.0.0-beta4 (o3-shop/shop-ce#364 and #369). In `v2.0.0-beta3` use the manual steps in [Update](../Installation/Update.md).
:::

`php o3 shop:update` does the steps after you have set the new version in `composer.json`. It keeps visitors out while the files and the database change.

## Before you run it

1. Back up the database and the project directory.
2. Set the new versions in `composer.json`, as described in [Update](../Installation/Update.md).
3. Try the update on a copy of the shop first.

## Preview

```
php o3 shop:update --dry-run
```

This runs `shop:doctor` and prints the commands that the update would run. Nothing is changed and maintenance mode stays as it is. Example:

```
would run composer update: /usr/local/bin/composer update --no-interaction
would run migrations: /usr/local/bin/php .../vendor/bin/oe-eshop-db_migrate migrations:migrate
would run views: /usr/local/bin/php .../vendor/bin/oe-eshop-db_views_generate
would run cache clear: /usr/local/bin/php .../bin/oe-console cache:clear
```

## Run it

```
php o3 shop:update
```

The steps, each printed with a check mark when it worked:

| Step | What it does |
|---|---|
| `shop:doctor` | Checks PHP, `.env`, database, directories and layout. An error stops the update before anything changed. Warnings do not stop it. |
| maintenance on | Switches [maintenance mode](MaintenanceMode.md) on, unless it is on already. |
| `composer update` | Runs `composer update --no-interaction`. It uses the `composer` in your `PATH`, else `composer.phar` in the project root. |
| `migrations` | Runs `vendor/bin/oe-eshop-db_migrate migrations:migrate`. |
| `views` | Regenerates the database views with `vendor/bin/oe-eshop-db_views_generate`. |
| `cache clear` | Runs `cache:clear`. |
| maintenance off | Switches maintenance mode off again. |

The steps after `composer update` run as new processes, so they use the code that Composer just installed, not the classes that were loaded before.

To skip Composer, because you updated the files by other means:

```
php o3 shop:update --no-composer
```

## Maintenance mode during the update

- The storefront answers `503` from the first step to the last. The admin and the command line keep working.
- If maintenance mode was already on when you started, the command leaves it on at the end. You switched it on, so you switch it off.
- If a step fails, the command stops, prints the step and its output, and leaves maintenance mode on. The storefront stays closed on purpose, because the shop may be half updated.

After a failure, fix the cause and run `php o3 shop:update` again. Or, to open the shop without finishing:

```
php o3 shop:maintenance off
```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | All steps worked. |
| `1` | `shop:doctor` found an error, maintenance mode could not be switched, or a step failed. |

## After the update

```
php o3 migrate:verify
php o3 module:check-compat
```

`migrate:verify` checks that the migrations ran and the views exist. `module:check-compat` shows modules that break with the new version. Then open the storefront and the admin, and check that your modules are still active.
