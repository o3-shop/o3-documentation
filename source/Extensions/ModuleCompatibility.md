# Module compatibility with 2.0

Modules for O3-Shop 1.x and OXID 6.4 are meant to keep working in 2.0: the public and
protected methods of the core keep the signatures they had in 1.7.3, and the shop still loads
modules with metadata 1.x. 2.0 does change the platform underneath, and a few module patterns
break. This page lists what to check, and describes the command that checks it for you.

For the update of a shop see [Update from 1.7 to 2.0](../User/Installation/UpdateTo2.md). A step-by-step checklist for migrating one module is [Migrating a module to 2.0](../Changes/ModuleMigration2.md).

## Check your modules automatically

```bash
php o3 module:check-compat                 # every installed module
php o3 module:check-compat acme_hello      # one module
php o3 module:check-compat --format=json
php o3 module:check-compat --strict        # exit code 1 on warnings too
```

(`oe:module:check-compat` with `vendor/bin/oe-console` in 2.0.0-beta3.)

The command reads the PHP files of the modules with a parser and never loads them, so a module
that would crash the shop can still be checked. It reports:

- **Overrides PHP rejects.** A module class whose method differs from the shop or library
  class it extends: `final`, `static`, visibility, parameter types, return types. These are fatal
  errors at runtime, and the commonest cause is a changed signature of a library class.
- **Missing classes.** References to classes that no longer exist in 2.0 or in the installed
  libraries.
- **Deprecated service definitions.** `factory: 'service:method'` in `services.yaml`.
- **Smarty access through the template engine service**, see below.

The exit code is 1 when there is an error. Run it after every shop update and in the CI of
your module. A parent class that cannot be loaded because its own dependencies are not
installed is reported as a warning.

## PHP 8.2

2.0 requires PHP 8.2 or newer and is tested on 8.2 to 8.5. For module code that means:

- Dynamic properties on your own classes are deprecated since PHP 8.2. Declare the properties,
  or add `#[\AllowDynamicProperties]`. Shop models read their database columns through magic
  methods, which are not affected.
- Since PHP 8.4, a parameter with a default `null` needs an explicit nullable type
  (`?Foo $x = null`).
- Do not add native types to parameters of methods you override from the core. The core has
  none there, and a mismatch is a fatal error.

## E-mail: PHPMailer 7

2.0 uses PHPMailer 7. A module that extends `Core\Email` (`oxemail`) and overrides
`setLanguage()` or `lang()`, or declares a `$language` property, must make them `static`,
otherwise PHP stops with a fatal error. `$this->ReplyTo` is now a list of `[address, name]`
pairs and no longer keyed by the address.

## Symfony 5.4

The container, the event dispatcher and the console moved from Symfony 3.4 to 5.4. The shop
keeps most old code working:

| Topic | 2.0 behaviour |
|---|---|
| Private services | Services are private by default in Symfony 5. The services a module or the project defines are made public by the shop, so `$container->get(MyService::class)` keeps working. Shop services stay private unless they are marked `public: true`; fetch them through the interface the shop makes public |
| Factories | `factory: 'service:method'` and `configurator:` in this short form still work but are deprecated. Write `factory: ['@service', 'method']` |
| `Symfony\Component\EventDispatcher\Event` | Removed in Symfony 5. The shop defines an alias to the new base class, so old event classes load. New code extends `Symfony\Contracts\EventDispatcher\Event` |
| `dispatch($eventName, $event)` | The old argument order still works; new code uses `dispatch($event, $eventName)` |
| `Symfony\Component\Lock\Factory` | Alias of `LockFactory` |
| Console commands | Commands extend Symfony Console 5.4. Return an `int` from `execute()`. A command with `setName()` in `configure()` and a bare `console.command` tag still works, but is constructed for every `list`; add `command` and `description` to the tag, see {ref}`The o3 console <console-writing-your-own-command>` |

## Smarty access

`getSmarty()`, `setSmarty()` and Smarty properties on the `TemplateEngineInterface` service
still work but are deprecated. Code that needs the Smarty object uses
`LegacySmartyEngineInterface`. `module:check-compat` reports the old calls.

## Themes and the template engine

The default theme of 2.0, O3-Theme 2.x, is a Twig theme. A module that changes the storefront
with Smarty template blocks has no effect there. Two ways:

- Provide Twig templates next to the Smarty ones, see
  {ref}`Module templates <moduletemplates-twig-templates>`. Keep the `blocks` entries for Smarty
  themes such as wave.
- Keep a Smarty theme. This is a decision of the shop owner; see the upgrade note in
  [Update from 1.7 to 2.0](../User/Installation/UpdateTo2.md).

Admin templates are Smarty in every case. The admin warns about active modules that have
storefront Smarty output but no Twig templates while a Twig theme is active.

The opt-in jQuery of O3-Theme (`activateJquery`) is jQuery 3.7.1 in 2.x instead of 2.2.4.
Scripts that use APIs removed in jQuery 3 (`.load()`, `.unload()`, `.error()` shorthands,
`.size()`, `.andSelf()`) need an update.

## Configuration without config.inc.php

Since 2.0.0-beta3 the shop reads `.env` only; `config.inc.php` and `cust_config.inc.php` are
not read. A module that reads a value with `Registry::getConfig()->getConfigParam('name')`
keeps working: the shop owner sets `O3SHOP_CONF_name` in `.env`. Document the variable in
the module's README. A module that includes or edits `config.inc.php` itself must stop doing
that.

## Paths and the layout

In the public layout the shop, its themes and Composer modules are in `vendor/`. Code that
builds paths with `OX_BASE_PATH . 'Application/...'`, `__DIR__ . '/../../../...'` or
`source/...` breaks. Use `Config::getViewsDir()`, `ViewConfig::getModulePath()` and
`ViewConfig::getModuleUrl()`. Shop log and temp directories are `var/log` and `var/tmp`.

A module also has to be autoloaded by its own `composer.json`; the root `composer.json` of
the project no longer lists module namespaces. Patches to files of the shop (a script that
edits `source/bootstrap.php`) have no target any more: use `config/bootstrap.custom.php`.

## composer.json of a module

- Require the shop line the module is made for, `"o3-shop/shop-ce": "~2.0.0"`, see
  [Module versioning](../Developer/ModuleVersioning.md). Put it in `require`, not in `require-dev`.
- A requirement on `oxid-esales/oxideshop-ce` (6.x) is satisfied by the shop, which declares
  `replace` for that package. Prefer the O3-Shop name.
- `php` should be `^8.2` or higher.
- Library requirements must not conflict with the shop's: Symfony 5.4, Doctrine DBAL 2.13,
  Monolog 2, PHPMailer 7, Twig 3, `psr/log` 1.x.

## What stays

- Metadata 1.0 to 2.1 load. New code should use 2.1.
- `oxNew()`, `Registry`, the `_parent` chain and the 6.x class aliases (`oxarticle`).
- `onActivate` and `onDeactivate` events.
- Template blocks, `templates` mappings and Smarty plugins on Smarty themes.
- Module settings and their admin screens.
- The old `oe:*` command names.
