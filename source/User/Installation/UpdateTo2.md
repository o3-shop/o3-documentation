# Update from 1.7 to 2.0

```{warning}
2.0 is in beta (`v2.0.0-beta3`). Test the update on a copy of your shop, never on production.
```

O3-Shop 2.0 no longer uses the `o3-shop/shop-metapackage-ce` package. The shop's own
`composer.json` lists the O3-Shop components directly, and the third-party libraries
(Symfony, Doctrine, …) follow the version ranges of `o3-shop/shop-ce` instead of fixed
versions.

A 1.7 installation requires the metapackage by name, so a plain `composer update` cannot
move it to 2.0. Convert the `composer.json` once with the script that ships with the
shop, then switch the components to 2.0.

What changes for you:

| | 1.7 | 2.0 |
|---|---|---|
| PHP | 7.4 to 8.2 | 8.2 or newer |
| Settings | `source/config.inc.php` | `.env` ([reference](../Configuration/EnvFile.md)) |
| File layout | `source/` | `source/` stays until you [convert it](../Configuration/PublicLayout.md); new installations use `public/` |
| Console | `vendor/bin/oe-console oe:*` | `php o3` (from 2.0.0-beta4), the old names keep working |

## Before you start

- Back up the database, the `composer.json` and the `source` directory.
- Check the [System Requirements](SystemRequirements.md) for 2.0. The shop needs PHP 8.2 or newer.
- Empty the **tmp** directory (`rm -rf source/tmp/*`). A cached service container from
  1.7 can break the console and the migration step during the update.
- If your `composer.json` requires `phpunit/phpunit` 8.x, raise it to `^9.6.4`: the
  testing library for 2.0 needs PHPUnit 9.6.

## Convert the composer.json

The conversion script ships with 2.0. In the main store directory, download it from the
2.0 release, preview the change, then run it:

```
curl -fsSLo pre-update.php https://raw.githubusercontent.com/o3-shop/shop-ce/v2.0.0-beta3/bin/pre-update.php
php pre-update.php --dry-run
php pre-update.php
rm pre-update.php
```

Use the script of the 2.0 release. The one shipped with 1.7.3 also copies the old
Symfony and Doctrine pins, which block 2.0.

The script:

- removes `o3-shop/shop-metapackage-ce` from `require`,
- adds the O3-Shop components (`o3-shop/*`) at the versions installed now,
- adds the `replace` entry for `oxid-esales/oxideshop-metapackage-ce`,
- leaves your own packages untouched,
- writes a backup to `composer.json.pre-update.bak`.

Running it a second time changes nothing. Options: `--dry-run` shows the changes and writes nothing, `--root=<dir>` names the shop root if it is not the current directory.

## Switch the components to 2.0

In `composer.json`, set the `o3-shop/*` entries in `require` to the 2.0 versions, and set
the stability. For `v2.0.0-beta3`:

```json
"require": {
    "o3-shop/shop-ce": "v2.0.0-beta3",
    "o3-shop/shop-facts": "v2.0.0-beta3",
    "o3-shop/o3-theme": "^v2.0.0-beta1",
    "o3-shop/wave-theme": "^v2.0.0-beta1",
    "o3-shop/shop-demodata-ce": "^v2.0.0-beta1",
    "o3-shop/tinymce-editor": "v2.0.0-beta1",
    "o3-shop/paypal-checkout": "v2.0.0-beta1",
    "o3-shop/gdpr-optin-module": "v2.3.5",
    "o3-shop/usercentrics": "v1.2.2"
},
"minimum-stability": "beta",
"prefer-stable": true
```

The list is the `require` block of [o3-shop/o3-shop v2.0.0-beta3](https://github.com/o3-shop/o3-shop/blob/v2.0.0-beta3/composer.json). Use the one of the release you update to.
Keep your own non-`o3-shop` requires and the `replace` block the script added.

If `require-dev` lists `o3-shop/testing-library` or `o3-shop/shop-ide-helper`, raise them
too: their 1.x versions only accept `o3-shop/shop-facts` 1.x, and `composer update` fails
with "requires o3-shop/shop-facts ^1.0".

```json
"require-dev": {
    "o3-shop/testing-library": "^v2.0.2",
    "o3-shop/shop-ide-helper": "^v2.0.0-beta1"
}
```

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

## Finish the update

Migrate the database, regenerate the database views and clear the cache:

```
vendor/bin/oe-eshop-db_migrate migrations:migrate
vendor/bin/oe-eshop-db_views_generate
vendor/bin/oe-console oe:cache:clear
```

Pass **only** `migrations:migrate` to `oe-eshop-db_migrate`: the second argument is the
edition filter, not an option.

If your `composer.json` defines its own `post-update-cmd` scripts, add the O3-Shop ones,
so that later updates migrate the database automatically:

```
"post-update-cmd": [
    "OxidEsales\\EshopCommunity\\Core\\ShopVersionGenerator::generate",
    "OxidEsales\\EshopCommunity\\Core\\MigrationsRunner::run"
]
```

## Move your settings to .env

From `v2.0.0-beta3` on, `source/config.inc.php` and `source/cust_config.inc.php` are no
longer read. The admin warns while they exist. This is a breaking change: values you
changed there are ignored until you move them.

1. Compare your `config.inc.php` with the [reference of all variables](../Configuration/EnvFile.md).
   Every setting has an `O3SHOP_CONF_*` variable. Set the ones you changed in the file
   `.env` in the project root.
2. A setting without a listed variable (for example one a module reads, such as
   `toscaUrl`) is set with its exact name after the prefix: `O3SHOP_CONF_toscaUrl="…"`.
   The type follows the OXID prefix (`bl…` bool, `i…` int, `a…` comma list or JSON).
3. Delete `source/config.inc.php` and `source/cust_config.inc.php`.
4. Make `.env` readable but not writable for the web server.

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

## Check the shop

Check the storefront, the admin and that your modules are still active.

:::{note}
The theme O3-Theme is updated to its Twig version (2.x) with this update. To keep a Smarty storefront, stay on O3-Theme 1.x before you update. Until an O3-Theme 1.x release also allows shop-ce 2.0, that means keeping the theme package on 1.x by hand. See the changelog of shop-ce ("Twig support").
:::

## The console

:::{note}
Available from 2.0.0-beta4 ([o3-shop/shop-ce#364](https://github.com/o3-shop/shop-ce/pull/364)).
:::

`vendor/bin/o3` (or `php o3` where the project has the file) is the new console. It works without a database: `php o3 shop:doctor` checks the setup, `php o3 shop:update` runs the update steps in one go. The old `oe-console` and `oe:*` command names keep working. See [Console](../Operation/Console.md).

## Optional: move to the public layout

An updated shop keeps `source/`. Do the steps above first, so the shop runs on 2.0 and its settings are in `.env`. Then see [Public layout](../Configuration/PublicLayout.md#convert-to-public-layout).

If you do not convert, your shop works as before. Composer keeps copying the shop into `source/`.
