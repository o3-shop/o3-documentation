# Module templates, controllers and assets

A module can add pages (controller and template), change parts of existing templates, ship
Smarty plugins and bring its own CSS, JavaScript and images. The storefront is rendered with
Smarty (`.tpl`) or Twig (`.html.twig`), depending on the active theme, so a module that
changes the storefront should provide both. The admin and CMS content always use Smarty.

## A new page: controller and template

Register the controller and the template in `metadata.php`:

```php
'controllers' => [
    'acme_hello' => \Acme\Hello\Controller\HelloController::class,
],
'templates' => [
    'acme_hello.tpl' => 'acme/hello/views/tpl/acme_hello.tpl',
],
```

The controller:

```php
<?php

namespace Acme\Hello\Controller;

use OxidEsales\Eshop\Application\Controller\FrontendController;

class HelloController extends FrontendController
{
    protected $_sThisTemplate = 'acme_hello.tpl';

    public function render()
    {
        $this->_aViewData['acmeGreeting'] = 'Hello!';

        return parent::render();
    }
}
```

The page is `index.php?cl=acme_hello`. Controllers that extend `FrontendController` render a
page with header and footer; a widget, a JSON endpoint or an admin page extends the matching
base class (`WidgetController`, `AdminController`, `AdminDetailsController`, ...).

The template, `views/tpl/acme_hello.tpl` (Smarty):

```smarty
[{capture append="oxidBlock_content"}]
    <h1>[{$acmeGreeting}]</h1>
[{/capture}]
[{include file="layout/page.tpl"}]
```

`templates` maps the template name the controller returns to a file. The path is relative to
the modules directory, so it starts with the module's `target-directory`.

### Twig page template

Under a Twig theme the shop resolves a page template to `.html.twig`. Add a file next to the
mapped `.tpl`; keep the `templates` mapping unchanged:

```text
views/tpl/acme_hello.tpl
views/tpl/acme_hello.html.twig
```

```twig
{% extends "layout/page.html.twig" %}

{% block content %}
    <h1>{{ acmeGreeting }}</h1>
{% endblock %}
```

Under O3-Theme 2.x a page extends `layout/page.html.twig` and fills the block `content`.

(moduletemplates-template-blocks-smarty)=

## Template blocks (Smarty)

A block replaces or extends a `[{block name="..."}]` in a Smarty template of the theme or the
admin. Declare it in the `blocks` key of `metadata.php` ({ref}`reference <modulemetadata-blocks>`)
and write the replacement file:

```php
'blocks' => [
    [
        'template' => 'layout/footer.tpl',
        'block'    => 'footer_main',
        'file'     => 'views/blocks/footer_main.tpl',
    ],
],
```

`views/blocks/footer_main.tpl`:

```smarty
[{$smarty.block.parent}]
<p>[{oxmultilang ident="ACME_HELLO_GREETING"}]</p>
```

`[{$smarty.block.parent}]` prints the original content (or the block of the module before
yours); leave it out to replace the block. Several modules can use the same block; `position`
orders them. Blocks work with Smarty themes only. To find block names, look into the theme's
`tpl` directory: every `[{block name="..."}]` is an extension point. Blocks are stored in the
database when the module is activated; after `metadata.php` changed, run `php o3
module:refresh-settings <module-id> --from-metadata`.

(moduletemplates-twig-templates)=

## Twig templates

For a Twig theme (O3-Theme 2.x) a module works with three kinds of files. They follow the
engine rules of the core; the full text is `docs/twig.md` in the shop-ce repository.

| What | Where in the module | Notes |
|---|---|---|
| Page template of a module controller | `.html.twig` file next to the mapped `.tpl` | No change in `metadata.php` |
| Own templates | `views/twig/<path>.html.twig` | Included as `@<moduleId>/<path>.html.twig` |
| Extension of a theme template | `views/twig/extensions/themes/<themeId>/<template>` | Uses `{% extends %}` and `{% block %}`. A file in `views/twig/extensions/themes/default/` applies to any theme |

The extension chain of a template is built per module: the file of the active (child) theme
first, then the parent theme, then `default`. The extensions of all active modules are chained
in the order in which the modules were activated. Extended layouts and included partials
(`{% include %}`, `include()`, `include_dynamic`) go through the chain as well.

An extension file extends the template it belongs to (same name) and overrides blocks. Example:
add a line to the footer of every theme with
`views/twig/extensions/themes/default/layout/footer.html.twig`:

```twig
{% extends 'layout/footer.html.twig' %}

{% block footer_main %}
    {{ parent() }}
    <p>{{ translate({ ident: 'ACME_HELLO_GREETING' }) }}</p>
{% endblock %}
```

`{{ parent() }}` prints the block of the theme (or of the extension before yours). An own
template, `views/twig/partials/box.html.twig`, is included like this:

```twig
{% include '@acme_hello/partials/box.html.twig' %}
```

Rules for Twig templates:

- The engine is chosen per render call: admin pages always render with Smarty, storefront
  pages and e-mails with the engine of the active theme.
- Storefront templates are autoescaped. Mark HTML explicitly with `|raw`: CMS content, long
  descriptions, HTML in translations. `seo_url`, `add_url_parameters`, `include_widget`,
  `include_dynamic`, `include_content`, `mailto`, `script` and `style` return safe markup.
  `translate` output is escaped.
- Smarty `blocks` do not apply to Twig themes.
- Not supported yet: a sorting configuration for extensions (the order is the activation
  order), `embed`, and names in `extends` or `include` that are not constants.
- After you add an extension file to a module that is already active, clear the cache:
  `php o3 cache:clear`.
- CMS content is parsed by Smarty also under a Twig theme.

When a Twig theme is active, the admin lists active modules that have storefront Smarty output
but no Twig templates (theme page and admin home). Activation is not blocked.

### Extending O3-Theme 2.x

O3-Theme 2.x keeps the block names of 1.x, with these changes that matter for modules:

- **Block `content`.** Pages extend `layout/page.html.twig` and fill `content` (inside
  `content_main`) instead of `[{capture append="oxidBlock_content"}]`. To change the main area
  of a page, extend `content` or one of the page's own blocks.
- **Detail tabs** (`page/details/inc/tabs.html.twig`). Each `details_tabs_*` block prints its
  navigation link when `tabPart == 'nav'` and its pane when `tabPart == 'content'`; the template
  renders every tab block twice. One block gives at most one tab, and all output and side
  effects of a tab block (includes, widgets, `script()`) must be gated by `tabPart`.
- **Popup pages** (`page/account/forgotpwd`, `page/account/register`,
  `page/account/register_success`, `page/info/content_plain`, `page/privatesales/login`) render
  in `layout/popup`, which has no `content` block. Extend their own blocks.
- Blocks that 1.x defined twice with different bodies are defined once and rendered again with
  `{{ block('...') }}`. An override applies to every place, as in 1.x.

The theme's `CHANGELOG.md`, section 2.0.0, lists every changed block.

## Smarty plugins

List the directories in `smartyPluginDirectories` ({ref}`reference <modulemetadata-smartyplugindirectories>`).
A file `function.acme_hello.php` in such a directory:

```php
<?php

function smarty_function_acme_hello($params, &$smarty)
{
    return 'Hello ' . ($params['name'] ?? 'world');
}
```

```smarty
[{acme_hello name="Nick"}]
```

Smarty plugins are available in Smarty templates only.

## Assets: CSS, JavaScript and images

Put the files in the module, for example `out/css/hello.css`, and build the URL with the view
config. In a Smarty template:

```smarty
<link rel="stylesheet" href="[{$oViewConf->getModuleUrl('acme_hello', 'out/css/hello.css')}]">
<img src="[{$oViewConf->getModuleUrl('acme_hello', 'out/img/hello.png')}]" alt="">
```

In Twig:

```twig
<link rel="stylesheet" href="{{ oViewConf.getModuleUrl('acme_hello', 'out/css/hello.css') }}">
```

`getModuleUrl($moduleId, $file)` returns the URL, `getModulePath($moduleId, $file)` the file
path on the server. Do not build either from `__DIR__` or `OX_BASE_PATH`: in the public layout
the module lives in `vendor/` and is reached through the link `public/modules/`.

## Admin templates

A module can add admin pages in the same way: a controller extending `AdminController` or
`AdminDetailsController`, registered in `controllers`, and a Smarty template in `templates`.
Admin menu entries come from a `menu.xml` file in the module root. Admin language files are in
`Application/views/admin/<lang>/`, see {ref}`Writing a module <writingmodules-translations>`.
The admin renders with Smarty always, whatever the storefront theme uses.
