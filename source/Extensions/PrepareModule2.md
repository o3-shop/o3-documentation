# Preparing a module for 2.0

This page is the starting point for module and theme authors. It says what 2.0 changes for a
module, what keeps working, in which order to go through it, and gives a checklist. The details
are on the pages it links to. A shop operator reads [Update from 1.7 to 2.0](../User/Installation/UpdateTo2.md) instead.

## What stays and what breaks

2.0 keeps the module structure of OXID 6.4 and O3-Shop 1.x: `metadata.php`, the class extension
chain (`_parent`), template blocks, `oxNew()` and `Registry`, `onActivate` and `onDeactivate`, and
the old `oe:*` command names. Public and protected methods of the core keep their 1.7.3
signatures. A module for 1.x therefore often runs unchanged. What can break:

| Area | Change in 2.0 | Where |
|---|---|---|
| PHP | 8.2 or newer; dynamic properties are deprecated | [PHP 8.2](ModuleCompatibility.md) |
| Symfony | 3.4 to 5.4: factories in `services.yaml`, events, console commands | [Symfony 5.4](ModuleCompatibility.md), [services](ModuleServices.md) |
| E-mail | PHPMailer 7: `setLanguage()`, `lang()`, `$language` are `static`; `ReplyTo` format | [E-mail](ModuleCompatibility.md#e-mail-phpmailer-7) |
| Smarty | The template engine service is Twig or Smarty; Smarty access via `getSmarty()` is deprecated | [Smarty access](ModuleCompatibility.md#smarty-access) |
| Themes | O3-Theme 2.x renders Twig; Smarty blocks do not apply to it | [Twig templates](ModuleTemplates.md#twig-templates) |
| Configuration | `config.inc.php` and `cust_config.inc.php` are not read; `.env` only | [Configuration](ModuleCompatibility.md) |
| Paths | In the public layout the shop is in `vendor/`; hard-coded paths break | [Paths and the layout](ModuleCompatibility.md#paths-and-the-layout) |
| Tests | `o3-shop/testing-library` 2.x: PHPUnit 9.6, no Selenium or Mink base classes | [Testing a module](../Developer/Testing.md#testing-a-module) |

## Work through it in this order

1. **Get a 2.0 shop to test in.** Follow [Update from 1.7 to 2.0](../User/Installation/UpdateTo2.md).
   A beta needs `"minimum-stability": "beta"` in the shop project's `composer.json`.
2. **Run the compatibility check** on the module, see [Check your modules automatically](ModuleCompatibility.md#check-your-modules-automatically)
   and [below](#run-the-check-in-ci). Fix the errors first: they are fatal in PHP.
3. **Go through the step-by-step list** in [Migrating a module to 2.0](../Changes/ModuleMigration2.md).
4. **Add Twig templates** if the module prints storefront output, see [Templates for both engines](#templates-for-both-engines).
5. **Set the version and the shop constraint** in `composer.json`, see [Module versioning](../Developer/ModuleVersioning.md).
6. **Run the module's tests** and activate it, see the checklist below.

Database migrations of a module (`migration/migrations.yml`, `php o3 make:migration`) work as
before, see [Module database changes](ModuleDatabase.md). New in 2.0 are extension points a module
can use: a [CAPTCHA provider](Modules.md#captcha-providers) and
[health checks](ModuleServices.md#health-checks), and the [o3 console](../Developer/Console.md)
with the generators `make:module`, `make:block` and `make:migration`.

## Templates for both engines

The theme decides the engine, not the module. A theme declares `'templateEngine' => 'twig'` (or
`'smarty'`) in `theme.php`; without the key it is Smarty, and a child theme inherits the engine of
its parent. O3-Theme 2.x is Twig, O3-Theme 1.x and wave stay Smarty. The admin always renders with
Smarty. Storefront pages and e-mails use the engine of the active theme.

A module that supports both kinds of shop in one release therefore ships both sets of files:

- The `.tpl` page templates and the `blocks` entries of `metadata.php` for Smarty themes.
- A `.html.twig` file next to each mapped `.tpl`, and files under `views/twig/` for Twig themes.
  The paths and the extension chain are in [Twig templates](ModuleTemplates.md#twig-templates).

The module needs no other switch: the shop picks the file that matches the engine. While a Twig
theme is active, the admin lists active modules that have storefront Smarty output but no Twig
templates; activation is not blocked.

Two points that are easy to miss when porting a template:

- **CMS content.** The content of CMS pages and snippets stays Smarty syntax and is parsed by
  Smarty, also under a Twig theme. In a Twig template use
  `{% ifcontent ident "oxagb" set oCont %}...{% endifcontent %}` instead of `[{oxifcontent}]`, and
  `{{ include_content('oxemailfooter') }}` instead of `[{oxcontent ident="oxemailfooter"}]`. Print the
  stored fields of a content (`oCont.oxcontent`, `oCont.oxtitle`) with `|raw`.
- **Autoescaping.** Twig escapes storefront templates. Add `|raw` for HTML only: CMS content, long
  descriptions, translations that contain tags. Never for user input. Templates under `email/plain/`
  are not escaped.

The full rules are in `docs/twig.md` of the shop-ce repository.

## Run the check in CI

`module:check-compat` reads the installed modules of a shop, so the job installs the module into a
2.0 shop first (the shop project with the module required by Composer or a path repository), then
runs:

```bash
php o3 module:check-compat <module-id> --format=json --strict
```

The exit code is 1 when the check finds an error, or a warning with `--strict`, and when the module
id is not installed; otherwise 0. `--format=json` is meant for machines. On 2.0.0-beta3 the command is
`vendor/bin/oe-console oe:module:check-compat`.

The check is static. It does not run the module, so it does not find changed behaviour at runtime,
templates for Twig themes, or code that writes its own configuration files. The unit and integration
tests of the module cover that, see [Testing a module](../Developer/Testing.md#testing-a-module).

## Checklist

Copy it into the merge request of the module.

- [ ] `php o3 module:check-compat <module-id> --strict` reports nothing.
- [ ] `composer.json` requires `php: ^8.2` and the shop line (`o3-shop/shop-ce: ~2.0.0`), one release line per shop line.
- [ ] Own classes declare their properties or carry `#[\AllowDynamicProperties]`.
- [ ] Overridden core methods keep the parameter types of the core (none added).
- [ ] `services.yaml` factories and configurators use `['@service', 'method']`; commands return an `int`.
- [ ] An `oxemail` extension follows PHPMailer 7 (`static` `setLanguage()`).
- [ ] No `getTemplateEngine()->getSmarty()`; Smarty code uses `LegacySmartyEngineInterface`.
- [ ] Twig templates exist for storefront output; `|raw` only on trusted HTML.
- [ ] Settings the module documents for `config.inc.php` are documented as `O3SHOP_CONF_<name>`; the module never writes config files.
- [ ] No hard-coded `source/`, `modules/` or `out/` paths; `Config::getViewsDir()` and `ViewConfig::getModulePath()` instead.
- [ ] Tests run on `o3-shop/testing-library` 2.x; an exact `phpunit/phpunit` pin is removed.
- [ ] The module activates, its settings page opens, and the storefront works with a Smarty and a Twig theme.
- [ ] The log of the shop shows no new deprecations from the module.

Questions and gaps: the [issue tracker](https://github.com/o3-shop/o3-shop/issues) of the project.
