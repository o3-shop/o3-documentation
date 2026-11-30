# Update from 1.7 to 2.0

O3-Shop 2.0 no longer uses the `o3-shop/shop-metapackage-ce` package. The shop's own
`composer.json` lists the O3-Shop components directly, and the third-party libraries
(Symfony, Doctrine, …) follow the version ranges of `o3-shop/shop-ce` instead of fixed
versions.

A 1.7 installation requires the metapackage by name, so a plain `composer update` cannot
move it to 2.0. Convert the `composer.json` once with the script that ships with the
shop, then switch the components to 2.0.

## Before you start

- Back up the database, the `composer.json` and the `source` directory.
- Update to the latest 1.7 release first, as described in [Update](Update.md).
  The conversion script in 1.7.4 and later copies only the O3-Shop components;
  older versions also copy the outdated third-party pins.
- Check the [System Requirements](SystemRequirements.md) for 2.0.

## Convert the composer.json

In the main store directory, preview the change, then run it:

```
php vendor/o3-shop/shop-ce/bin/pre-update.php --dry-run
php vendor/o3-shop/shop-ce/bin/pre-update.php
```

The script:

- removes `o3-shop/shop-metapackage-ce` from `require`,
- adds the O3-Shop components (`o3-shop/*`) at the versions installed now,
- adds the `replace` entry for `oxid-esales/oxideshop-metapackage-ce`,
- leaves your own packages untouched,
- writes a backup to `composer.json.pre-update.bak`.

Running it a second time changes nothing.

## Switch the components to 2.0

In `composer.json`, replace every `o3-shop/*` entry in `require` with the entries from the
`composer.json` of [o3-shop/o3-shop v2.0.0](https://github.com/o3-shop/o3-shop/blob/v2.0.0/composer.json).
Keep your own packages and the `replace` entry.

## Update dependencies

```
composer update -W --no-plugins --no-scripts --no-dev
composer update -W --no-dev
```

`-W` allows Composer to update the third-party libraries as well. Only specify the
**--no-dev parameter** if you don't need the development related files.

If Composer reports a conflict with one of your own packages, that package does not
support 2.0 yet: update it, or remove it before the update.

## Finish

Empty the **tmp** directory, migrate the database and regenerate the database views,
as described in [Update](Update.md):

```
rm -rf source/tmp/*
vendor/bin/oe-eshop-db_migrate migrations:migrate
vendor/bin/oe-eshop-db_views_regenerate
```
