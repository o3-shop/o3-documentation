# Architecture overview

This page describes how O3-Shop 2.0 is put together: where the code lives, how classes are
named and extended, and which parts of the shop you can plug into. Read it before you write
a [module](../Extensions/Modules.md) or change the core.

O3-Shop is a community fork of OXID eShop CE 6.4. The core keeps the OXID 6.4 object model
(`oxNew()`, the `Registry`, class extension chains), and next to it a Symfony 5.4 dependency
injection container holds the newer parts of the code. Both worlds run in the same request
and call each other.

## The shop-ce repository

The shop itself is the package `o3-shop/shop-ce`. Its code is in `source/`:

| Directory | Content |
|---|---|
| `source/Application/` | Storefront and admin code: `Controller/` (also `Controller/Admin/`), `Component/`, `Model/`, plus `views/` (templates of the admin, `o3-theme` and `wave` themes) and `translations/` (language files of the shop) |
| `source/Core/` | The framework of the legacy code: `Registry`, `Config`, `Language`, `Session`, the module and class loading, database access, `Email`, `Utils*` |
| `source/Internal/` | The container-based code, see [below](#the-internal-namespace) |
| `source/Setup/` | The web setup wizard (`/Setup`) |
| `source/migration/` | Database migrations of the shop (`data/Version*.php`, `migrations.yml`) |
| `source/admin/` | Entry points of the admin (`index.php`, `oxajax.php`) |
| `source/modules/` | Modules that ship with the repository (the TinyMCE editor and test modules) |
| `source/out/` | Static assets: pictures, media, theme assets |

The entry points `index.php`, `widget.php`, `oxseo.php`, `getimg.php` and `health.php` all
load `source/bootstrap.php`, which loads the Composer autoloader, the `.env` settings, the
container and the shop framework.

(architecture-where-the-files-are-in-a-project)=

### Where the files are in a project

A shop is installed as a Composer project. In 2.0 there are two layouts:

- **Public layout** (default for new installations). The shop, its themes and its Composer
  modules stay in `vendor/`. The project holds `public/` (the document root: entry points,
  `.htaccess`, `out/`), `var/` (logs, compiled templates, module and theme links), `config/`
  and `packages/` (your own modules and themes). The shop code is then in
  `vendor/o3-shop/shop-ce/source/`.
- **Legacy layout** (updated 1.x shops until they are converted). Composer copies the shop
  into `source/`, and themes and modules into `source/Application/views/` and
  `source/modules/`.

[Update from 1.7 to 2.0](../User/Installation/UpdateTo2.md) describes the update. For
extension code the difference is: never build paths into the shop with `__DIR__` or
`OX_BASE_PATH . 'Application/...'`. Use the API (`Config::getViewsDir()`,
`ViewConfig::getModulePath()`, `ViewConfig::getModuleUrl()`).

## Namespaces

There are two namespaces for every shop class:

| Namespace | Meaning |
|---|---|
| `OxidEsales\EshopCommunity\` | The real code. Maps to `source/` (PSR-4). Example: `OxidEsales\EshopCommunity\Application\Model\Article` |
| `OxidEsales\Eshop\` | The **unified namespace**: one stable name per class, independent of the edition. `OxidEsales\Eshop\Application\Model\Article` is a generated class that extends the Community class |

Module code and project code always use the unified namespace (`OxidEsales\Eshop\...`).
Never import `OxidEsales\EshopCommunity\...` classes outside the `Internal` namespace, and
never extend them: a module that extends `OxidEsales\Eshop\Application\Model\Article` is
extended in turn by other modules, and the shop loads the whole chain.

The generated files are written by the
{ref}`unified namespace generator <packages-unified-namespace-generator>` when Composer
installs or updates the shop. A new core class only gets its `OxidEsales\Eshop\` name when
it is listed in `source/Core/Autoload/UnifiedNameSpaceClassMap.php`.

The 6.x class names (`oxarticle`, `oxemail`, ...) still work as aliases, see
`source/Core/Autoload/BackwardsCompatibilityClassMap.php`. They are deprecated; use the
namespaced names in new code.

## Creating objects: oxNew and Registry

The legacy code does not use `new` for shop classes. Two functions hand out the instances:

```php
use OxidEsales\Eshop\Application\Model\Article;
use OxidEsales\Eshop\Core\Registry;

$article = oxNew(Article::class);          // a new object, including all module extensions
$article->load($articleId);

$config  = Registry::getConfig();          // a shared instance (singleton per class)
$lang    = Registry::getLang();
$logger  = Registry::getLogger();
```

- `oxNew($className, ...$arguments)` creates a new object. It resolves the **extension
  chain**: if modules extend the class, the object is an instance of the last module class
  in the chain, whose ancestors are the other module classes and finally the shop class.
  Use `oxNew()` instead of `new` for every shop class that modules may extend.
- `Registry::get($className)` returns one shared instance per class. `Registry` also has
  getters for the common helpers: `getConfig()`, `getSession()`, `getLang()`, `getUtils()`,
  `getRequest()`, `getLogger()` and others.

`getConfigParam()` on the config object reads a setting (database, `.env`,
module settings); `Registry::getRequest()->getRequestParameter('name')` reads request data.

(architecture-class-extension-chains)=

## Class extension chains

Modules change shop behaviour by **extending** shop classes, declared in the `extend` key of
`metadata.php`. A module class extends the virtual parent `<ClassName>_parent`:

```php
namespace Acme\Hello\Model;

class Article extends Article_parent
{
    public function isBuyable()
    {
        return parent::isBuyable() && $this->inCategory('acme-sale-stop') === false;
    }
}
```

When the module is active, `oxNew(Article::class)` returns an `Acme\Hello\Model\Article`
whose `Article_parent` is the shop class (or the previous module in the chain). The chain
order of the active modules is configurable in the admin. See
[Module metadata](../Extensions/ModuleMetadata.md) for the `extend` key.

Rules for extensions in 2.0:

- Keep the signature of the method you override. Public and protected methods of the core
  keep their 1.7.3 signatures on purpose, without native parameter types, so that modules
  written for O3-Shop 1.x and OXID 6.4 keep working. Do not add parameter types to an
  override.
- Do not extend classes from `Internal`. Use the services of that namespace instead, see
  below.

## The Internal namespace

`source/Internal/` (`OxidEsales\EshopCommunity\Internal\`) is the newer, container-based
part of the shop. Its classes are services in a Symfony DI container; the interfaces are the
API.

| Directory | Content |
|---|---|
| `Internal/Container/` | `ContainerFactory`: gives the legacy code access to the container |
| `Internal/Domain/` | Business logic: authentication, captcha, contact form, email, migration commands, reviews, revocation |
| `Internal/Framework/` | Infrastructure: modules, themes, configuration, console, database, events, logger, templating (Smarty and Twig), health checks |
| `Internal/Transition/` | The way back from the container into the legacy code: `ShopAdapter`, the shop events, `Context` |
| `Internal/ReleaseTooling/` | The code behind `bin/release` |

Implementations can change between versions. Only interfaces that are marked `@stable` in
their doc block follow the deprecation procedure; every other interface may change, but
stays stable within a patch release. When a module injects an `Internal` service, it
depends on that interface.

(architecture-the-di-container-and-servicesyaml)=

### The DI container and services.yaml

Services are defined in `services.yaml` files. `source/Internal/services.yaml` imports the
files of all areas (`Internal/Framework/*/services.yaml`, `Internal/Domain/*/services.yaml`,
and so on). A service definition looks like this (from
`Internal/Domain/Contact/services.yaml`):

```yaml
services:
  _defaults:
    autowire: true
    public: false

  OxidEsales\EshopCommunity\Internal\Domain\Contact\Form\ContactFormBridgeInterface:
      class: OxidEsales\EshopCommunity\Internal\Domain\Contact\Form\ContactFormBridge
      public: true
```

The container is compiled and cached in the compile directory
(`container_cache.php`). After you change a `services.yaml` or the constructor of a service,
clear the cache with `php o3 cache:clear` (see [The o3 console](Console.md)).

Legacy code gets a service from the container. Every class that extends `Core\Base` (models,
controllers, ...) has a `getContainer()` method; elsewhere use the factory:

```php
use OxidEsales\EshopCommunity\Internal\Container\ContainerFactory;

$container = ContainerFactory::getInstance()->getContainer();
$service = $container->get(SomeInterface::class);
```

Symfony 5.4 makes services private by default. Only services marked `public: true` can be
fetched with `get()`. The services that a module or the project defines are always made
public, so modules written for OXID 6.4 keep working.

Files outside the shop add services in two ways:

- **A module** ships a `services.yaml` in its root. The shop imports it when the module is
  activated. See [Module services, events and commands](../Extensions/ModuleServices.md).
- **A project** can put services in `var/configuration/configurable_services.yaml`. The
  shop loads this file after the module services.

### The bridge pattern

Legacy classes are not services, so they cannot get a service injected. The link between
both worlds is a **bridge**: a public service with a small interface that the legacy code
fetches from the container. The contact page is an example:

```php
// source/Application/Controller/ContactController.php
/** @var ContactFormBridgeInterface $contactFormBridge */
$contactFormBridge = $this->getContainer()->get(ContactFormBridgeInterface::class);
$form = $contactFormBridge->getContactForm();
```

`ContactFormBridge` is the only public service of the contact form. It composes the other
services of that area, which stay private. Other bridges: `UserReviewBridgeInterface`,
`ModuleActivationBridgeInterface`, `ModuleSettingBridgeInterface`, the theme bridges.

When you add container-based code to the core, follow this pattern: business logic in
private services, one public bridge with an interface for the legacy caller.

In the other direction, `Internal/Transition/Adapter/ShopAdapter` lets container services
call legacy functions without depending on the legacy classes.

(architecture-events)=

## Events

The shop uses the Symfony event dispatcher (`Symfony\Component\EventDispatcher\EventDispatcherInterface`),
extended by `ShopAwareEventDispatcher`, which skips subscribers that belong to a module that
is not active in the current shop.

Shop events are in `Internal/Transition/ShopEvents/`: `AfterModelInsertEvent`,
`AfterModelUpdateEvent`, `BeforeModelUpdateEvent`, `BeforeModelDeleteEvent`,
`AfterModelDeleteEvent`, `BasketChangedEvent`, `ViewRenderedEvent`,
`AfterRequestProcessedEvent`, `ApplicationExitEvent`, `BeforeSessionStartEvent`,
`BeforeHeadersSendEvent`, `AllCookiesRemovedEvent` and `AfterAdminAjaxRequestProcessedEvent`.
Module activation dispatches `FinalizingModuleActivationEvent`,
`BeforeModuleDeactivationEvent` and `FinalizingModuleDeactivationEvent`
(`Internal/Framework/Module/Setup/Event/`).

A subscriber is a service tagged `kernel.event_subscriber`; the
{ref}`module page <moduleservices-event-subscribers>` shows an example.

## Extension points at a glance

| You want to | Use | Page |
|---|---|---|
| Change a shop class | Class extension (`extend` in `metadata.php`) | [Module metadata](../Extensions/ModuleMetadata.md) |
| Add a storefront or admin page | `controllers` + `templates` in `metadata.php` | [Module templates](../Extensions/ModuleTemplates.md) |
| Change a part of a template | Template block (Smarty) or `views/twig/extensions` (Twig) | [Module templates](../Extensions/ModuleTemplates.md) |
| Add your own service | `services.yaml` in the module | [Module services](../Extensions/ModuleServices.md) |
| React to a shop event | A service tagged `kernel.event_subscriber` | [Module services](../Extensions/ModuleServices.md) |
| Add a console command | A service tagged `console.command` | [Module services](../Extensions/ModuleServices.md) |
| Add a health check for `/health` | A service tagged `oxid.health.check` that implements `HealthCheckInterface` | [Module services](../Extensions/ModuleServices.md) |
| Add a CAPTCHA provider | A service tagged `oxid.captcha.provider` | {ref}`Modules <modules-captcha-providers>` |
| Add database tables or data | Module migrations | [Module database](../Extensions/ModuleDatabase.md) |
| Change the look of the shop | A [child theme](../Extensions/Themes.md) | [Themes](../Extensions/Themes.md) |
| Add or change a language | A [language pack](../Extensions/LanguagePacks.md) | [Language packs](../Extensions/LanguagePacks.md) |

## Templates

The storefront can render with Smarty 2.6 (`.tpl`) or Twig 3 (`.html.twig`). The active
theme decides: a theme declares `'templateEngine' => 'twig'` or `'smarty'` in `theme.php`.
The admin and the CMS content always use Smarty. See
[Themes](../Extensions/Themes.md) and [Module templates](../Extensions/ModuleTemplates.md).

## Configuration

Since 2.0.0-beta3 the shop reads its configuration from the `.env` file only. Every value
is an `O3SHOP_CONF_*` variable; `source/config.inc.php` and `cust_config.inc.php` are no
longer read. A setting that has no documented variable, for example one that a module
reads, is set with its exact name: `O3SHOP_CONF_toscaUrl="..."`. Code reads such a value as
before with `Registry::getConfig()->getConfigParam('toscaUrl')`.

Settings that are changed in the admin, and the settings that modules declare in
`metadata.php`, are stored in the database (`oxconfig`) and in the project configuration
under `var/configuration/`.
