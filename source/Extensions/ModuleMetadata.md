# Module metadata

`metadata.php` in the root of a module describes what the module contains. The shop reads it
when the module is installed (`composer require`, `composer update`,
`module:install-configuration`) and again on `module:refresh-settings --from-metadata`.
Module metadata 2.1 is the current version and the one that `make:module` writes.

```php
<?php

$sMetadataVersion = '2.1';

$aModule = [
    'id'          => 'acme_hello',
    'title'       => ['de' => 'Hallo', 'en' => 'Hello'],
    'description' => ['de' => 'Beispielmodul', 'en' => 'Example module'],
    'thumbnail'   => 'out/img/hello.png',
    'version'     => '1.0.0',
    'author'      => 'Acme',
    'url'         => 'https://example.com',
    'email'       => 'info@example.com',
    'extend'      => [],
    'controllers' => [],
    'templates'   => [],
    'blocks'      => [],
    'settings'    => [],
    'events'      => [],
    'smartyPluginDirectories' => [],
];
```

## Metadata versions

| `$sMetadataVersion` | Keys |
|---|---|
| `1.0`, `1.1`, `1.2` | `extend`, `templates`, `blocks`, `settings`, `events` (from 1.1), and `files` (classes without namespace; deprecated) |
| `2.0` | Adds `controllers`; `files` is gone |
| `2.1` | Adds `smartyPluginDirectories` |

A key that is not defined for the declared version is rejected. Use `2.1` for new modules.
Modules with older metadata versions still load.

## Identification keys

| Key | Meaning |
|---|---|
| `id` | Required. The module id: unique in the shop, used on the command line and in the database. Never change it after release. Use `vendor_name`; the generator uses `acme_hello` for `acme/hello` |
| `title` | Name in the admin. A string, or an array indexed by language code (`'de'`, `'en'`). A string is taken as the language in `lang`, default `en` |
| `description` | Text in the admin, same format as `title`. May contain HTML |
| `lang` | Language code of a string `title` and `description` |
| `thumbnail` | Path of an image inside the module, shown in the module list |
| `version` | Version of the module. `bin/release` does not update it for modules; keep it in step with the tag |
| `author`, `url`, `email` | Shown in the admin |

## extend

Class extensions: the shop class as key, the module class as value.

```php
'extend' => [
    \OxidEsales\Eshop\Application\Model\Article::class => \Acme\Hello\Model\Article::class,
    \OxidEsales\Eshop\Core\Email::class                => \Acme\Hello\Core\Email::class,
],
```

- The key must be a class of the unified namespace `OxidEsales\Eshop\`. Activation fails with
  "Module should not extend shop edition class" for an `OxidEsales\EshopCommunity\` key and
  with "Module tries to extend non existent shop class" for a class that does not exist.
- The module class extends `<ClassName>_parent`, see
  {ref}`Architecture overview <architecture-class-extension-chains>`.
- Several modules can extend the same class. The order of the chain is set in the admin
  (*Extensions → Modules*, tab *Installed Shop Modules*).

## controllers

New controllers (storefront pages, admin pages, widgets). The key is the controller id that
the shop uses in the `cl` request parameter, the value is the class:

```php
'controllers' => [
    'acme_hello' => \Acme\Hello\Controller\HelloController::class,
],
```

The page is then reachable as `index.php?cl=acme_hello`. Use a lowercase id with a vendor
prefix. An id or a class that another module or the shop already registers stops the
activation.

## templates

Maps a template name to a file of the module. The name is what the controller returns as its
template; the path is relative to the **modules directory**, so it starts with the module's
`target-directory`.

```php
'templates' => [
    'acme_hello.tpl' => 'acme/hello/views/tpl/acme_hello.tpl',
],
```

A template can differ per theme: nest the mapping under the theme id.

```php
'templates' => [
    'acme_hello.tpl' => 'acme/hello/views/tpl/acme_hello.tpl',
    'o3-theme' => [
        'acme_hello.tpl' => 'acme/hello/views/tpl/o3/acme_hello.tpl',
    ],
],
```

With a Twig theme, the shop looks for a `.html.twig` file next to the mapped `.tpl` file; see
{ref}`Module templates <moduletemplates-twig-templates>`.

(modulemetadata-blocks)=

## blocks

A **template block** replaces or extends a `[{block name="..."}]` of a theme or admin template
(Smarty themes only):

```php
'blocks' => [
    [
        'template' => 'layout/footer.tpl',
        'block'    => 'footer_main',
        'file'     => 'views/blocks/footer_main.tpl',
        'position' => 5,
    ],
],
```

| Key | Meaning |
|---|---|
| `template` | The shop template that contains the block (relative to the theme's `tpl/`, for the admin to `admin/tpl/`) |
| `block` | The name of the block |
| `file` | The module's template file, **relative to the module root** |
| `position` | Optional number. With several modules on the same block, lower numbers come first. Default 0 |
| `theme` | Optional theme id. The block only applies when this theme is active |

See {ref}`Module templates <moduletemplates-template-blocks-smarty>`.

(modulemetadata-settings)=

## settings

Settings appear in the module's configuration page in the admin.

```php
'settings' => [
    [
        'group'  => 'main',
        'name'   => 'acmeHelloGreeting',
        'type'   => 'str',
        'value'  => 'Hello',
    ],
    [
        'group'       => 'main',
        'name'        => 'acmeHelloMode',
        'type'        => 'select',
        'value'       => 'short',
        'constraints' => 'short|long',
    ],
    [
        'group'    => 'main',
        'name'     => 'acmeHelloEnabled',
        'type'     => 'bool',
        'value'    => true,
        'position' => 1,
    ],
],
```

| Key | Meaning |
|---|---|
| `name` | Required. Name of the setting. Use a vendor prefix |
| `type` | Required: `bool`, `str`, `num`, `arr` (list of strings), `aarr` (key/value list), `select`, `password` |
| `value` | Default value. A list for `arr`, an associative array for `aarr`, a string for `select` |
| `group` | Optional. Settings with the same group are shown together |
| `constraints` | For `select`: the options, separated by `\|` |
| `position` | Order within the group |

Labels come from the module's admin language files, `module_options.php` in
`Application/views/admin/<lang>/`:

```php
<?php

$sLangName = 'English';

$aLang = [
    'charset' => 'UTF-8',

    'SHOP_MODULE_GROUP_main'            => 'Main settings',
    'SHOP_MODULE_acmeHelloGreeting'     => 'Greeting',
    'HELP_SHOP_MODULE_acmeHelloGreeting' => 'Text shown at the top of the start page.',
    'SHOP_MODULE_acmeHelloMode'         => 'Mode',
    'SHOP_MODULE_acmeHelloMode_short'   => 'Short',
    'SHOP_MODULE_acmeHelloMode_long'    => 'Long',
];
```

| Ident | Label of |
|---|---|
| `SHOP_MODULE_GROUP_<group>` | The group |
| `SHOP_MODULE_<name>` | The setting |
| `HELP_SHOP_MODULE_<name>` | The help text (optional) |
| `SHOP_MODULE_<name>_<option>` | An option of a `select` |

Read a setting in code:

```php
use OxidEsales\EshopCommunity\Internal\Framework\Module\Configuration\Bridge\ModuleSettingBridgeInterface;
use OxidEsales\EshopCommunity\Internal\Container\ContainerFactory;

$bridge = ContainerFactory::getInstance()->getContainer()->get(ModuleSettingBridgeInterface::class);
$greeting = $bridge->get('acmeHelloGreeting', 'acme_hello');
$bridge->save('acmeHelloGreeting', 'Hi', 'acme_hello');
```

or, as in all OXID 6.4 modules, with `Registry::getConfig()->getConfigParam('acmeHelloGreeting')`.
In a service, inject `ModuleSettingBridgeInterface` instead of using the container directly.

When a new version of a module adds a setting, `module:refresh-settings --from-metadata` adds it
with its default and keeps the values that the shop owner set.

## events

```php
'events' => [
    'onActivate'   => '\Acme\Hello\Core\Events::onActivate',
    'onDeactivate' => '\Acme\Hello\Core\Events::onDeactivate',
],
```

Only these two events exist. The value is a callable string `Class::method` of a static
method. The shop calls it after activation and before deactivation, for example to create
tables or clear caches. For other events (a model was saved, a basket changed) subscribe to
{ref}`shop events <moduleservices-event-subscribers>`.

```php
namespace Acme\Hello\Core;

class Events
{
    public static function onActivate(): void
    {
        // create data, clear caches
    }

    public static function onDeactivate(): void
    {
    }
}
```

(modulemetadata-smartyplugindirectories)=

## smartyPluginDirectories

Directories with Smarty plugins, relative to the module root. The directory must exist and be
readable, or activation fails.

```php
'smartyPluginDirectories' => [
    'Application/views/smarty/plugins',
],
```

A plugin is a file named after the Smarty rules, for example `function.acme_hello.php`, with the
function `smarty_function_acme_hello($params, &$smarty)`.

## What is not in metadata.php

- Services, event subscribers and console commands are in `services.yaml`, see
  [Module services, events and commands](ModuleServices.md).
- Translations are found by their file names, see {ref}`Writing a module <writingmodules-translations>`.
- Database migrations are found through `migration/migrations.yml`, see
  [Module database](ModuleDatabase.md).
- Twig templates and extensions of Twig theme templates are found by their directory, see
  {ref}`Module templates <moduletemplates-twig-templates>`.
