# Packages and tools

O3-Shop 2.0 is not one repository. `o3-shop/shop-ce` is the shop; a set of small packages
next to it does the work around it: installing files, generating classes, running
migrations, finding paths. This page says what each package does and which command or class
you meet in daily work.

In 2.0 there is no metapackage any more. The project `o3-shop/o3-shop` (`composer
create-project o3-shop/o3-shop`) lists the components directly in its `composer.json`.

## shop-ce

`o3-shop/shop-ce`, type `oxideshop`. The shop code, the templates of the admin, the tests
and the developer tooling (`docker.sh`, `bin/release`). See the
[architecture overview](Architecture.md).

Its `bin` entries: `o3` (the [console](Console.md)), `bin/oe-console` (the same
application, kept for old scripts) and `bin/release` (the release tool).

(packages-shop-composer-plugin)=

## shop-composer-plugin

`o3-shop/shop-composer-plugin`, type `composer-plugin`. Composer cannot know that a shop,
a module and a theme go into different directories. The plugin reacts to the package type
in `composer.json`:

| Type | What the plugin does |
|---|---|
| `oxideshop` | Installs the shop. Legacy layout: copies it to `source/`. Public layout: publishes `public/` and creates `config/` and `var/` |
| `oxideshop-module` | Installs the module files (copy or link, see below) and installs its configuration into the shop |
| `oxideshop-theme` and `o3shop-theme` | Installs a theme. Its `assets-directory` goes to `out/<theme>/` |
| `oxideshop-component` | Installs a component |

The target directory comes from `extra.oxideshop.target-directory` of the package
(default: the part of the package name after the slash). `extra.oxideshop.blacklist-filter`
lists files that are not installed, `extra.oxideshop.assets-directory` names the asset
directory of a theme.

With the **public layout** (`"extra": {"oxideshop": {"layout": "public"}}` in the root
`composer.json`) the plugin does not copy modules and themes. It links them into
`var/modules/<target-directory>` and `var/themes/<theme>`, and links the theme assets into
`public/out/<theme>`. A change in a path package is visible at once; only a change in the
package's own `composer.json` needs `composer update <package>`.

When a module package is installed or updated, its `metadata.php` is read and its
configuration is stored in the project configuration. The module is **not** activated by
Composer: activate it with `php o3 module:activate <module-id>` or in the admin.

## shop-facts

`o3-shop/shop-facts`, namespace `OxidEsales\Facts\`. Answers "where is what" without booting
the shop, so installers and command line tools can use it before a shop exists:

```php
use OxidEsales\Facts\Facts;

$facts = new Facts();
$facts->getShopRootPath();   // project root
$facts->getSourcePath();     // the shop's source directory
$facts->getPublicPath();     // document root
$facts->getModulesPath();
$facts->getThemesPath();
$facts->getLogsPath();
$facts->isPublicLayout();
$facts->getDatabaseHost();   // database settings read from .env
$facts->getMigrationPaths(); // the migration suites
```

(packages-unified-namespace-generator)=

## unified-namespace-generator

`o3-shop/shop-unified-namespace-generator`, a Composer plugin with the command
`vendor/bin/oe-eshop-unified_namespace_generator`. It writes one class file per shop class
into its own `generated/OxidEsales/Eshop/` directory: `OxidEsales\Eshop\Application\Model\Article`
is a class that extends `OxidEsales\EshopCommunity\Application\Model\Article` and defines
the 6.x alias (`oxarticle`). The files are generated, not committed, and the plugin runs
the generator on `composer install` and `composer update`. The class list is
`source/Core/Autoload/UnifiedNameSpaceClassMap.php` in shop-ce.

## db-views-generator

`o3-shop/shop-db-views-generator`, command `vendor/bin/oe-eshop-db_views_generate`. The
shop reads most tables through database views (`oxv_<table>` and `oxv_<table>_<language>`). The
command recreates them. Run it after every update that contains a database migration;
`php o3 shop:update` does it for you. Exit code `0` is success, `1` an exception (details in
`oxideshop.log`), `2` an unknown error.

## doctrine-migration-wrapper

`o3-shop/shop-doctrine-migration-wrapper`, command `vendor/bin/oe-eshop-db_migrate`. A
wrapper around Doctrine Migrations that runs several migration suites in one call: the
shop's own (`source/migration/`), the project's (`source/migration/project_data`) and the
migrations of every module that has a `migration/migrations.yml`.

```bash
vendor/bin/oe-eshop-db_migrate migrations:migrate           # all suites
vendor/bin/oe-eshop-db_migrate migrations:status
vendor/bin/oe-eshop-db_migrate migrations:generate <suite>  # e.g. a module id
```

The second argument selects one suite. Do not pass anything else there: the argument is the
suite name, not a flag. [Module database](../Extensions/ModuleDatabase.md) shows how a
module provides migrations. `php o3 migrate:status` and `php o3 migrate:verify` report the
state of the shop's own migrations.

## demodata-installer

`o3-shop/shop-demodata-installer`, command `vendor/bin/oe-eshop-demodata_install`. Copies
the pictures of the demo data package (`o3-shop/shop-demodata-ce`) into the shop's `out/`
directory. The setup wizard and `php o3 shop:install --demodata` call it.

## ide-helper

`o3-shop/shop-ide-helper`, a development dependency. It generates `.ide-helper.php` and
`.phpstorm.meta.php/oxid.meta.php` in the project root. They give your IDE code completion
for the old class names and make the virtual `Article_parent` classes of modules resolvable.
`composer install` and `composer update` run it. Run it again after you change the
`extend` key of a module:

```bash
php o3 ide-helper
```

## testing-library

`o3-shop/testing-library`, a development dependency. PHPUnit setup, database restoring and
the `runtests` command that the shop's own test suite and module tests use. See
[Testing](Testing.md).

## Themes and modules maintained by O3-Shop

| Package | Repository | Content |
|---|---|---|
| `o3-shop/o3-theme` | `o3-Theme` | The default theme, Bootstrap 5. 2.x is a Twig theme, 1.x a Smarty theme |
| `o3-shop/wave-theme` | `wave-theme` | The older Smarty theme |
| `o3-shop/tinymce-editor` | `tinymce-editor` | WYSIWYG editor of the admin |
| `o3-shop/paypal-checkout` | `paypal-module` | PayPal Checkout |
| `o3-shop/gdpr-optin-module` | `gdpr-optin-module` | GDPR opt-in |
| `o3-shop/usercentrics` | `usercentrics` | Cookie consent |
| `o3-shop/simple-captcha`, `o3-shop/google-recaptcha-module`, `o3-shop/altcha-module` | `captcha-module`, `googlerecaptcha-module`, `altcha-module` | CAPTCHA providers |
| `o3-shop/smarty` | `smarty` | Smarty 2.6 fork for current PHP versions |

All repositories are in the [o3-shop organization](https://github.com/o3-shop). Report
issues in the central tracker, [o3-shop/o3-shop](https://github.com/o3-shop/o3-shop/issues).
