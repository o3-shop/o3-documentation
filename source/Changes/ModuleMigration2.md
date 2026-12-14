# Migrating a module to 2.0

Modules for O3-Shop 1.x and OXID 6.4 keep working in 2.0 in most cases: 2.0 keeps the 1.7.3
signatures of public and protected methods, maps the removed Symfony classes and makes the services of
modules public. This checklist covers what still breaks or is deprecated. The full list of changes is
on [Changes from 1.7 to 2.0](2.0.md).

## 1. Run the compatibility check

In a 2.0 shop, with the module installed:

```
vendor/bin/oe-console oe:module:check-compat              # every installed module
vendor/bin/oe-console oe:module:check-compat acme_hello   # one module id
vendor/bin/oe-console oe:module:check-compat --format=json --strict
```

The check reads the module's PHP files without loading them and reports overrides that PHP rejects
against the 2.0 core, classes that no longer exist, `services.yaml` factories in the old notation and
Smarty access through the template engine service. It exits with 1 on errors (`--strict`: on warnings
too). Missing vendor dependencies of a module show up as missing classes.

## 2. Composer and version

Require the shop line in the module's `composer.json` and keep one branch per shop line, as described in
[Module versioning](../Developer/ModuleVersioning.md):

```json
{
  "require": {
    "php": "^8.2",
    "o3-shop/shop-ce": "~2.0.0"
  }
}
```

To install a 2.0 beta, the shop project needs `"minimum-stability": "beta"`.

## 3. PHP 8.2

- 2.0 requires PHP 8.2; 8.2 to 8.5 are tested. Assigning an undeclared property is deprecated in PHP 8.2.
  Core classes that assigned properties dynamically now declare them. A module class that assigns its own
  properties declares them, or carries `#[\AllowDynamicProperties]`.
- A module may redeclare a property that core declares (`public $foo;`); this is allowed again.
- Keep the 1.7.3 signature when you override a core method. PHP rejects a parameter type that the core
  method does not declare.

## 4. E-mail class (PHPMailer 7)

PHPMailer 7 made `setLanguage()` and `lang()` and the `$language` property `static`, and stores the
`ReplyTo` entries as `[address, name]` pairs. An `oxemail` extension must follow:

```php
// before
class MyEmail extends MyEmail_parent
{
    public function setLanguage($langcode = 'en', $lang_path = '')
    {
        return parent::setLanguage($langcode, $lang_path);
    }
}

// after
class MyEmail extends MyEmail_parent
{
    public static function setLanguage($langcode = 'en', $lang_path = '')
    {
        return parent::setLanguage($langcode, $lang_path);
    }
}
```

Code that reads `$this->ReplyTo` expects `['info@example.com' => ['info@example.com', 'Shop']]` in 1.x and
`[['info@example.com', 'Shop']]` in 2.0. The 1.7.4 release
requires PHPMailer 7.4 as well, so test this on 1.7.4 too.

## 5. services.yaml

The Symfony 3.4 short notation for factories and configurators still works but is deprecated; the variant
with `@` is rejected by Symfony 5.4 and stops the container from building.

```yaml
# before
services:
  Acme\Hello\Service\Greeter:
    factory: 'acme.greeter_factory:create'

# after
services:
  Acme\Hello\Service\Greeter:
    factory: ['@acme.greeter_factory', 'create']
```

Core services are private in Symfony 5.4. Services of a module are loaded as public, so
`$container->get(...)` on your own services still works; prefer constructor injection.

## 6. Symfony 5.4

Core moved from Symfony 3.4 to 5.4. Code in a module that uses Symfony classes directly:

- `Symfony\Component\EventDispatcher\Event` and `Symfony\Component\Lock\Factory` are still available as
  aliases. Use `Symfony\Contracts\EventDispatcher\Event` and `Symfony\Component\Lock\LockFactory`.
- Check console commands, event subscribers and DI code against the
  [Symfony 4.0 to 5.4 upgrade notes](https://github.com/symfony/symfony/blob/5.4/UPGRADE-5.0.md). A command's
  `execute()` should return an `int`.

## 7. Smarty access on the template engine

The engine behind the `TemplateEngineInterface` service is the theme's engine, Twig or Smarty. In 1.x it was
always Smarty. `getSmarty()` and `setSmarty()` on it still work, but are deprecated. Inject the legacy
interface for Smarty-only code:

```php
// before
$smarty = $container->get(TemplateRendererBridgeInterface::class)
    ->getTemplateRenderer()
    ->getTemplateEngine()
    ->getSmarty();

// after: constructor injection
use OxidEsales\EshopCommunity\Internal\Framework\Smarty\Legacy\LegacySmartyEngineInterface;

public function __construct(private LegacySmartyEngineInterface $smartyEngine)
{
}
// ... $this->smartyEngine->getSmarty();
```

`UtilsView::getSmarty()` is not affected. The admin and CMS content (`parseThroughSmarty`) are always
Smarty.

## 8. Templates for Twig themes

O3-Theme 2.x renders `.html.twig`. A module with storefront output needs Twig templates for a Twig theme;
the Smarty templates stay for Smarty themes. The admin lists active modules without Twig templates.

- **Page templates:** keep the `templates` mapping in `metadata.php` and add a `.html.twig` file next to the
  mapped `.tpl`.
- **Own templates:** put them in `views/twig/` and address them as `@<moduleId>/<path>.html.twig`.
- **Extending theme templates:** put a file in
  `views/twig/extensions/themes/<themeId>/<template>` (or `.../themes/default/<template>`) that uses
  `{% extends %}` and `{% block %}`. The `blocks` entries of `metadata.php` apply to Smarty themes only.
- **Escaping:** Twig escapes output. Mark HTML as safe with `|raw`; many core getters return text that is
  already escaped.

The block names of O3-Theme 1.x stay; 2.x adds a `content` block and changes the detail tabs. Read
[docs/twig.md](https://github.com/o3-shop/shop-ce/blob/v2.0.0-beta3/docs/twig.md) in shop-ce for the rules
(sections "Modules" and "O3-Theme 2.x for module authors").

## 9. Configuration from .env

`config.inc.php` and `cust_config.inc.php` are not read in 2.0. A module that documents an entry for
`config.inc.php` now documents an `.env` variable. A setting without a prefix list entry is set as
`O3SHOP_CONF_<exact setting name>`; the type follows the OXID prefix (`bl` bool, `i` int, `a` list or JSON).
`getConfigParam()` returns it as before.

```php
// before: config.inc.php
$this->toscaUrl = 'https://tosca.example.com';
```

```
# after: .env
O3SHOP_CONF_toscaUrl="https://tosca.example.com"
```

## 10. Public layout (only if the shop uses it)

In the opt-in public layout the shop lives in `vendor/o3-shop/shop-ce/source`, and the shop base path
(`getShopBasePath()`, `sShopDir`) is `public/`. Code that builds paths into the shop breaks. Use the API:

```php
// before
$file = OX_BASE_PATH . 'Application/views/wave/tpl/layout/base.tpl';

// after
$dir  = \OxidEsales\Eshop\Core\Registry::getConfig()->getViewsDir();
$path = $viewConfig->getModulePath('acme_hello', 'views/blocks/foo.tpl');
```

Patching shop files from a build script no longer works either; put code into `config/bootstrap.custom.php`.
A module needs a `composer.json` with `"type": "oxideshop-module"` and `extra.oxideshop.target-directory`.
See the [public layout section](https://github.com/o3-shop/shop-ce/blob/v2.0.0-beta3/UPGRADE-2.0-BETA.md)
of the upgrade guide.

## 11. Tests

`o3-shop/testing-library` 2.x requires PHPUnit 9.6 and drops the Selenium, Mink and Codeception base classes
(`AcceptanceTestCase`, `MinkWrapper`, the `runtests-*` runners). Unit and integration tests keep working.
Move browser tests to Playwright, or stay on testing-library 1.x.

## 12. After the change

```
vendor/bin/oe-console oe:cache:clear
vendor/bin/oe-console oe:module:refresh-settings   # apply changed metadata.php to the active module
vendor/bin/oe-console oe:module:check-compat acme_hello
```

`oe:module:refresh-settings` keeps the settings an admin configured. From the upcoming beta4 on, the same
commands are available as `php o3 cache:clear` and `php o3 module:activate`; `php o3 make:module acme/hello`
creates a module package.
