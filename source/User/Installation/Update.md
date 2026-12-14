# Update

This page describes how to update **within a release line**: from one 2.0 release to the next 2.0 release, and from one 1.7 release to the next 1.7 release.

```{note}
Updating from 1.7 to 2.0? Follow [Update from 1.7 to 2.0](UpdateTo2.md): 2.0 no longer uses the metapackage.
```

## Update O3-Shop 2.0

### Before you start

- Back up the database and the project directory (at least `composer.json`, `composer.lock`, `.env`, `packages/` and the uploaded pictures in `public/out/`).
- Read the release notes of the new version for breaking changes.
- Try the update on a copy of the shop first. 2.0 is in beta.

### Set the new version

In 2.0 the project's `composer.json` lists the O3-Shop components directly. Open `composer.json` and set `o3-shop/shop-ce` and `o3-shop/shop-facts` to the new version. Compare the other `o3-shop/*` entries with the `composer.json` of the same release of [o3-shop/o3-shop](https://github.com/o3-shop/o3-shop/releases). Example:

```
composer require --no-update o3-shop/shop-ce:v2.0.0-beta4 o3-shop/shop-facts:v2.0.0-beta4
```

(update-with-console)=

### Update with one command

:::{note}
Available from 2.0.0-beta4 ([o3-shop/shop-ce#364](https://github.com/o3-shop/shop-ce/pull/364) and [#369](https://github.com/o3-shop/shop-ce/pull/369)). Not in `v2.0.0-beta3`: use the manual steps below.
:::

```
php o3 shop:update
```

The command works through these steps and prints `✔` or `✖` for each:

1. `shop:doctor` checks PHP, `.env`, the database, the directories and the layout. Any `✖` stops the update before anything is changed.
2. It switches [maintenance mode](../Operation/MaintenanceMode.md) on, unless it is on already.
3. `composer update --no-interaction`
4. `migrations:migrate` (database migrations)
5. `oe-eshop-db_views_generate` (database views)
6. `cache:clear`
7. It switches maintenance mode off. It stays on when you switched it on yourself before.

If a step fails, the command stops and the storefront stays in maintenance mode. Fix the error, then run `php o3 shop:update` again, or `php o3 shop:maintenance off`.

Options:

| Option | Effect |
|---|---|
| `--dry-run` | Runs the doctor and prints the steps. Changes nothing. |
| `--no-composer` | Skips `composer update` (for a deployment that already ran `composer install`). |

(update-by-hand)=

### Update step by step

Run everything in the project root (the directory with `composer.json` and `vendor/`).

```
composer update --no-dev
vendor/bin/oe-eshop-db_migrate migrations:migrate
vendor/bin/oe-eshop-db_views_generate
vendor/bin/oe-console oe:cache:clear
```

- Only specify the **--no-dev parameter** if you don't need the development related files.
- Pass **only** `migrations:migrate` to `oe-eshop-db_migrate`: the second argument is the edition filter, not an option.
- Composer runs the migrations after an update by itself, when the `post-update-cmd` of your `composer.json` contains `OxidEsales\\EshopCommunity\\Core\\MigrationsRunner::run` (the project template does). Running the command again is harmless.
- `oe:cache:clear` is also available as `cache:clear` from 2.0.0-beta4.

Then check the storefront, the admin and that your modules are still active.

### Legacy layout (`source/`)

A 2.0 shop that was updated from 1.7 and not converted to the [public layout](../Configuration/PublicLayout.md) still keeps its files in `source/`. Composer copies the new files there during the update:

- Composer asks which files may be overwritten. Answer **y**, otherwise `source/` keeps the old files.
- Non-interactive runs (`--no-interaction`, deploy scripts) overwrite the files, as `o3-shop/shop-composer-plugin` v1.2.6 and newer do. `.env`, `.htaccess`, `robots.txt`, the favicon and the offline page are only copied when missing. Set the environment variable `O3SHOP_SKIP_SOURCE_OVERWRITE=1` to keep the old files instead.
- Individual changes in `source/` to modules or themes are overwritten. Use a child theme or a module of your own.
- Empty the compile directory: `rm -rf source/tmp/*`

## Update O3-Shop 1.7

These steps are for a shop that stays on 1.7 (use Composer 2.2).

### Update metapackage version in the composer.json file

Open a terminal window and navigate to the main store directory.

Execute following Composer command to update. Match the name with the version you want to update to (in the example 1.7.3):

```
composer require --no-update o3-shop/shop-metapackage-ce:v1.7.3
```

### Update dependencies

Update all required libraries executing the Composer command:

```
composer update --no-plugins --no-scripts --no-dev
```

Only specify the **--no-dev parameter** if you don’t need the development related files.


### Perform the update running the scripts

```
composer update --no-dev
```

```{note}
The update will overwrite any changes you may have made to modules or themes in the source directory.

Background: During a store update, Composer first loads the new data into the **vendor** directory. Then the data is copied to the **source** directory. This replaces the files of the store, the modules and the themes.

Your individual customizations of the O3-Shop or changes to third-party modules are only safe from being overwritten by the update if you have made the changes through one of the shop's extension options (component, module, child theme).
```

```{attention}
During the update you will be asked which packages may be overwritten.

To ensure that only compatible and tested packages are installed and to avoid inconsistencies and malfunctions caused by incorrectly implemented modules or themes, you have to confirm the queries with *Yes*.
```

### Empty ***tmp*** directory

To ensure that the cached items do not contain incompatibilities, empty the **tmp** directory:

```
rm -rf source/tmp/*
```

### Migrate database

```
vendor/bin/oe-eshop-db_migrate migrations:migrate
```

### Regenerate database views

Depending on the changes and store edition, the store may go into maintenance mode after the update.
To prevent this, regenerate the database views with the following command:

```
vendor/bin/oe-eshop-db_views_regenerate
```
