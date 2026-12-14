# Writing a module

This page takes you from nothing to an active module: create the package, add code, activate
it, and change it. The other pages of this section go deeper:
[Module metadata](ModuleMetadata.md), [services, events and
commands](ModuleServices.md), [templates](ModuleTemplates.md),
[database](ModuleDatabase.md) and [compatibility](ModuleCompatibility.md).

A module is a Composer package of the type `oxideshop-module`. Its `metadata.php` tells the
shop what the module contains. Composer installs the files, the shop reads `metadata.php`
and stores the configuration, and you activate the module in the admin or on the command
line.

:::{note}
The generators of `php o3` are available from 2.0.0-beta4 (o3-shop/shop-ce#364), with
`php o3` as the console. With 2.0.0-beta3, create the files by hand (see
[the files of a module](#the-files-of-a-module)) and use `vendor/bin/oe-console` with the
`oe:` command names, for example `oe:module:activate`.
:::

## Create the module

In the root of your project (the directory with `composer.json`):

```bash
php o3 make:module acme/hello
```

The command writes the package to `packages/acme/hello/`, adds the path repository
`packages/*/*` to the project's `composer.json` if it is not there, and runs
`composer require acme/hello:@dev`. Options:

| Option | Meaning |
|---|---|
| `--namespace=<Vendor\Name>` | PHP namespace of the module. Default: `Acme\Hello` (StudlyCase of vendor and name) |
| `--title=<text>` | Title shown in the admin. Default: derived from the name |
| `--no-require` | Only write the files; run `composer require acme/hello:@dev` yourself |

The command refuses to write into an existing directory. The generated package:

```text
packages/acme/hello/
├── composer.json
├── metadata.php
├── services.yaml
├── README.md
├── src/
├── Application/
│   ├── translations/{de,en}/acme_hello_lang.php
│   └── views/admin/{de,en}/acme_hello_admin_lang.php
```

In the {ref}`public layout <architecture-where-the-files-are-in-a-project>`
Composer links the package, so changes in `packages/acme/hello/` apply at once. In the legacy
layout `source/` holds a copy, and every change needs `composer update acme/hello`.

## The files of a module

### composer.json

```json
{
    "name": "acme/hello",
    "description": "Hello",
    "type": "oxideshop-module",
    "autoload": {
        "psr-4": {
            "Acme\\Hello\\": "src/"
        }
    },
    "extra": {
        "oxideshop": {
            "target-directory": "acme/hello"
        }
    }
}
```

- `type: oxideshop-module` makes the {ref}`composer plugin <packages-shop-composer-plugin>`
  install the module.
- `extra.oxideshop.target-directory` is the directory of the module below the shop's modules
  directory (`var/modules/` in the public layout, `source/modules/` in the legacy layout). It is
  also the prefix of the paths in the `templates` key of `metadata.php`.
- `autoload` is normal Composer autoloading. The classes of the module are autoloaded
  through Composer, not by the shop. Do not list module namespaces in the root `composer.json`.
- `extra.oxideshop.blacklist-filter` is a list of globs for files that are not installed
  (`tests/**/*`, `docs/**/*`).

Before you release the module, declare the shop line it supports in `require`, for example
`"o3-shop/shop-ce": "~2.0.0"`, see [Module versioning](../Developer/ModuleVersioning.md).

### metadata.php

```php
<?php

$sMetadataVersion = '2.1';

$aModule = [
    'id'          => 'acme_hello',
    'title'       => 'Hello',
    'description' => '',
    'version'     => '1.0.0',
    'author'      => 'acme',
    'extend'      => [],
    'controllers' => [],
    'templates'   => [],
    'blocks'      => [],
    'settings'    => [],
    'events'      => [],
];
```

`id` identifies the module in the database, the configuration and `module:activate`. It must
be unique and must never change after release. The keys are described in
[Module metadata](ModuleMetadata.md).

### services.yaml

```yaml
services:
  _defaults:
    autowire: true
    public: false
```

The shop imports this file when the module is activated. See
[Module services, events and commands](ModuleServices.md).

(writingmodules-translations)=

### Translations

The language files are named `*_lang.php` and are loaded for every active module:

- `Application/translations/<lang>/*_lang.php` for the storefront,
- `Application/views/admin/<lang>/*_lang.php` for the admin.

```php
<?php

$sLangName = 'English';

$aLang = [
    'charset' => 'UTF-8',
    'ACME_HELLO_GREETING' => 'Hello!',
];
```

Use module-specific ident prefixes (`ACME_HELLO_...`) so that your keys do not clash with
other modules. In a template: `[{oxmultilang ident="ACME_HELLO_GREETING"}]` (Smarty).
`Application/views/admin/<lang>/module_options.php` holds the labels of module settings, see
{ref}`Module metadata <modulemetadata-settings>`.

A language pack uses the same mechanism to provide a whole language, see
[Language packs](LanguagePacks.md).

## Add code: extend a shop class

Extend the shop's `Article` model. The class lives in `src/Model/Article.php` and extends the
virtual parent `Article_parent`:

```php
<?php

namespace Acme\Hello\Model;

class Article extends Article_parent
{
    /**
     * Articles in the category "acme-sale-stop" can not be bought.
     */
    public function isBuyable()
    {
        return parent::isBuyable() && !$this->inCategory('acme-sale-stop');
    }
}
```

Register it in `metadata.php`: the key is the shop class (unified namespace), the value the
module class:

```php
'extend' => [
    \OxidEsales\Eshop\Application\Model\Article::class => \Acme\Hello\Model\Article::class,
],
```

Rules:

- Always extend the unified namespace class (`OxidEsales\Eshop\...`) and use it as the key.
- Keep the signature of the method you override. Do not add native parameter types to it.
- Create shop objects with `oxNew()`, so that other modules can extend them too.
- Call `parent::` unless you replace the behaviour on purpose.

Run `php o3 ide-helper` after you add an `extend` entry, so that your IDE resolves
`Article_parent`.

## Activate the module

Composer installed the files and stored the module's configuration. The module is not active
yet.

```bash
php o3 module:activate acme_hello
```

Or: admin, *Extensions → Modules*, select the module, *Activate*. Activation checks the
configuration (class extensions, controllers, events, service files), writes the module's
settings, templates and blocks to the shop, rebuilds the class extension chain and runs the
`onActivate` event of the module. `php o3 module:deactivate acme_hello` reverses it.

If activation fails, the message names the problem: a class that cannot be loaded, a
controller id that is already used by another module, a missing directory.

## Change the module

| Change | What to do |
|---|---|
| PHP code of a class that is already registered | Nothing in the public layout. In the legacy layout `composer update acme/hello`. Clear the cache if a service constructor changed: `php o3 cache:clear` |
| `metadata.php` (new extension, template, block, setting, controller) | `php o3 module:refresh-settings acme_hello --from-metadata`. This re-reads `metadata.php`, keeps the settings the shop owner changed, and does not deactivate the module |
| `services.yaml` | `php o3 cache:clear`. If the module had no `services.yaml` when it was activated, deactivate and activate it once: activation adds the file to the project's service imports |
| Templates | Clear the template cache, `php o3 cache:clear`, unless the shop is in development mode |

`composer update acme/hello` also installs the configuration again. `module:refresh-settings`
without `--from-metadata` re-applies the stored configuration.

## Without the generator

The generator only writes files. A module in a project without it is the same structure:
create the three files `composer.json`, `metadata.php` and `services.yaml`, add the path
repository to the project's `composer.json`, and require the package:

```json
"repositories": [
    { "type": "path", "url": "packages/*/*" }
],
```

```bash
composer require acme/hello:@dev
```

To keep a module in its own Git repository, require it from there (`vcs` repository or
Packagist) instead; the package itself does not change.

## Classic modules

Modules for O3-Shop 1.x and OXID 6.4 consist of the same parts and work unchanged in 2.0:
a directory with `metadata.php` below the modules directory, with or without a Composer
package. The differences are listed in [Module compatibility](ModuleCompatibility.md). New
modules should be Composer packages with namespaced classes.
