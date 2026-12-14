# Modules

Extend the functionality of your O3-Shop with modules.

Use modules to

- map the business model of a shop operator
- to change the different areas of the online shop
  - the presentation of articles and categories
  - the order process
  - the payment
  - the shipping
  - offers and bonuses
- connect Enterprise Resource Planning (ERP) or content management systems with the O3-Shop
- exchange information with systems for Customer Relationship Management (CRM) and Product Information Management (PIM)

This part of the documentation describes modules for the O3-Shop. How modules are
branched and versioned per shop line is described in
[Module versioning](../Developer/ModuleVersioning.md).

## Install and activate a module

A module is a Composer package of the type `oxideshop-module`. Install it in the project root
and activate it:

```bash
composer require o3-shop/paypal-checkout
php o3 module:activate osc_paypal
```

Composer copies or links the files and stores the module's configuration; it does not activate
the module. Activate and configure it in the admin under *Extensions → Modules*, or with
`php o3 module:activate <module-id>`. (`vendor/bin/oe-console oe:module:activate` in 2.0.0-beta3.)
`php o3 module:check-compat` checks installed modules for code that breaks in this shop version.

## Write a module

| Page | Content |
|---|---|
| [Writing a module](WritingModules.md) | Create a module with `php o3 make:module`, extend a shop class, activate, change |
| [Module metadata](ModuleMetadata.md) | The keys of `metadata.php` 2.1: extend, controllers, templates, blocks, settings, events |
| [Module services, events and commands](ModuleServices.md) | `services.yaml`, event subscribers, console commands, health checks |
| [Module templates, controllers and assets](ModuleTemplates.md) | Pages, template blocks, Twig templates, Smarty plugins, assets |
| [Module database changes](ModuleDatabase.md) | Migrations in a module |
| [Module compatibility with 2.0](ModuleCompatibility.md) | What changes for modules written for 1.x and OXID 6.4 |
| [Language packs](LanguagePacks.md) | A module that provides a language |

The [architecture overview](../Developer/Architecture.md) explains the object model and the
container that modules build on.

## Themes

[Themes](Themes.md) describes the structure of a theme, the template engines and the asset
build. [Creating a child theme](Childtheme.md) shows how to adapt a theme without changing it.

(modules-captcha-providers)=

## CAPTCHA providers

O3-Shop protects its standard frontend forms — contact, newsletter, registration,
forgot password, price alarm, suggest and invite — against automated abuse with a
CAPTCHA. The CAPTCHA layer is **pluggable**: the storefront widget and the central
**Admin → CAPTCHA** configuration screen are part of the O3-Shop core, while the actual
CAPTCHA implementation is supplied by a provider module. Providers register themselves
via the `oxid.captcha.provider` service tag, so the active protection method can be
chosen in the admin without changing the shop core, and further providers can be added
simply by installing a module.

The following providers are available. This page is only an overview — see the linked
project for each provider's installation and configuration details:

- {{ '[Simple Captcha]({}../../projects/captcha/)'.format(baseurl) }} — the built-in graphical image challenge (distorted characters).
- [Google reCAPTCHA](https://github.com/o3-shop/googlerecaptcha-module) — Google reCAPTCHA v2, v2 Invisible and v3 (score-based).
- [Altcha](https://github.com/o3-shop/altcha-module) — self-hosted, privacy-friendly proof-of-work CAPTCHA (no third-party calls, GDPR-clean).

Developers can add their own provider by implementing the core `CaptchaProviderInterface`
and registering it with the `oxid.captcha.provider` service tag.

## Further modules

- {{ '[TinyMCE editor]({}../../projects/tinymce/)'.format(baseurl) }}
