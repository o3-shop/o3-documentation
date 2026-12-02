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
- Check the [System Requirements](SystemRequirements.md) for 2.0.
- Empty the **tmp** directory (`rm -rf source/tmp/*`). A cached service container from
  1.7 can break the console and the migration step during the update.
- If your `composer.json` requires `phpunit/phpunit` 8.x, raise it to `^9.6.4`: the
  testing library for 2.0 needs PHPUnit 9.6.

## Convert the composer.json

The conversion script ships with 2.0. In the main store directory, download it from the
2.0 release, preview the change, then run it:

```
curl -fsSLo pre-update.php https://raw.githubusercontent.com/o3-shop/shop-ce/v2.0.0/bin/pre-update.php
php pre-update.php --dry-run
php pre-update.php
rm pre-update.php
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

When Composer asks whether the files in `source`, the themes and the modules may be
overwritten, answer **y**, as in every [Update](Update.md). Otherwise `source` keeps the
1.7 admin templates and language files.

If you run Composer non-interactively (`--no-interaction`, a deploy script), the
questions are answered with their default **N**. `o3-shop/shop-composer-plugin` v1.2.6
and newer overwrite the shop files in that case; with an older plugin, run
`composer run-script post-update-cmd` once afterwards and answer **y**.

If Composer reports a conflict with one of your own packages, that package does not
support 2.0 yet: update it, or remove it before the update.

## Check your modules

Modules for O3-Shop 1.x and OXID 6.4 keep working in 2.0. Check these points in your own
modules:

- **E-mail class:** 2.0 uses PHPMailer 7. A module that extends `oxemail` and overrides
  `setLanguage()` or `lang()`, or declares a `$language` property, must make them
  `static`. Otherwise PHP stops with a fatal error. `$this->ReplyTo` is now a list of
  `[address, name]` pairs and is no longer keyed by the address.
- **services.yaml:** the short form `factory: 'service:method'` (and the same for
  `configurator:`) still works but is deprecated. Use
  `factory: ['@service', 'method']`.
- **Smarty access:** `getSmarty()`, `setSmarty()` and Smarty properties on the
  `TemplateEngineInterface` service still work but are deprecated. Use
  `LegacySmartyEngineInterface`.

## Finish

Empty the **tmp** directory, migrate the database and regenerate the database views,
as described in [Update](Update.md):

```
rm -rf source/tmp/*
vendor/bin/oe-eshop-db_migrate migrations:migrate
vendor/bin/oe-eshop-db_views_regenerate
```

If your `composer.json` defines its own `post-update-cmd` scripts, add the O3-Shop ones,
so that later updates migrate the database automatically:

```
"post-update-cmd": [
    "OxidEsales\\EshopCommunity\\Core\\ShopVersionGenerator::generate",
    "OxidEsales\\EshopCommunity\\Core\\MigrationsRunner::run"
]
```
