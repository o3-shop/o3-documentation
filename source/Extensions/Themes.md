# Themes

A theme controls the look of the storefront: templates, language files for the theme's texts,
styles, scripts and images, and the settings that the shop owner changes under *Extensions →
Themes*. Most projects do not write a theme from scratch. They derive a [child
theme](Childtheme.md) from O3-Theme and change what they need.

## Themes in O3-Shop 2.0

| Theme | Package | Engine | Notes |
|---|---|---|---|
| O3-Theme 2.x | `o3-shop/o3-theme` | Twig | The default theme of 2.0. Bootstrap 5. Branch `b-2.0` of the repository `o3-Theme` |
| O3-Theme 1.x | `o3-shop/o3-theme` | Smarty | The line for O3-Shop 1.x. The released 1.x tags require `o3-shop/shop-ce: ^1.2`, so Composer does not install them next to 2.0 yet |
| Wave | `o3-shop/wave-theme` | Smarty | The older theme, kept for existing shops. Built with Grunt |
| Admin | part of `shop-ce` (`source/Application/views/admin`) | Smarty | The admin theme. An [admin child theme](#admin-child-theme) can override it |

The core never switches the active theme or engine on its own.

## Template engines

A theme declares its engine in `theme.php`:

```php
'templateEngine' => 'twig',   // or 'smarty'
```

- Without the key the engine is `smarty`, so existing themes keep working.
- A child theme inherits the engine of its parent unless it declares its own. A Smarty child
  of a Twig parent can not work; the admin shows a warning that names both themes.
- The engine is chosen on every render call. Admin pages are always Smarty. Storefront pages,
  widgets and e-mails (also when sent from the admin) use the engine of the theme. CMS content
  (content pages and snippets, long descriptions, newsletters) is parsed by Smarty, also under a
  Twig theme.
- If the configured theme no longer exists, the shop falls back to Smarty and logs a warning.

Twig templates have the extension `.html.twig`. Controllers still name their template as
`page/checkout/basket.tpl`; under a Twig theme the shop resolves
`page/checkout/basket.html.twig`. Twig autoescapes storefront templates; mark HTML explicitly
with `|raw`. The rules for Twig themes and modules are in
{ref}`Module templates <moduletemplates-twig-templates>`.

## Layout of a theme package

```text
o3-theme/
├── theme.php             id, title, version, parent, engine, settings
├── composer.json
├── tpl/                  templates (*.html.twig or *.tpl)
├── de/ en/               lang.php and theme_options.php for each language
├── out/                  assets: CSS, JavaScript, images, fonts
└── build/                sources of the assets (only in the repository)
```

### composer.json

```json
{
    "name": "o3-shop/o3-theme",
    "description": "Responsive Theme for O3-Shop",
    "type": "oxideshop-theme",
    "require": {
        "o3-shop/shop-ce": "^2.0"
    },
    "extra": {
        "oxideshop": {
            "target-directory": "o3-theme",
            "assets-directory": "out/o3-theme"
        }
    }
}
```

- `type`: `oxideshop-theme`. O3-Theme itself uses the equivalent `o3shop-theme`.
- `target-directory`: the directory of the theme below the themes directory. It is the theme id.
- `assets-directory`: the directory in the package that is published to `out/<theme>/`.
  Everything in it is served as static files.
- `blacklist-filter`: files that are not installed (`build/**/*`, `package.json`, ...).

With the {ref}`public layout <architecture-where-the-files-are-in-a-project>` the
theme is linked to `var/themes/<theme>` and the assets to `public/out/<theme>`. In the legacy layout
Composer copies the theme to `source/Application/views/<theme>` and the assets to
`source/out/<theme>`.

(themes-themephp)=

### theme.php

```php
<?php

$aTheme = [
    'id'             => 'o3-theme',
    'title'          => 'O3-Theme',
    'description'    => 'O3-Theme is O3-Shops official responsive theme based on Bootstrap 5.',
    'thumbnail'      => 'theme.png',
    'version'        => '2.0.0',
    'author'         => '<a href="https://www.o3-shop.com">O3-Shop</a>',
    'templateEngine' => 'twig',
    'settings'       => [
        [
            'group' => 'colors',
            'name'  => 'sPrimaryColor',
            'type'  => 'str',
            'value' => '#82BA00',
        ],
        [
            'group'       => 'display',
            'name'        => 'sDefaultListDisplayType',
            'type'        => 'select',
            'value'       => 'grid',
            'constraints' => 'grid|line',
        ],
    ],
];
```

| Key | Meaning |
|---|---|
| `id` | Must equal the name of the theme directory |
| `title`, `description`, `thumbnail`, `version`, `author`, `url`, `email` | Shown in the admin; `thumbnail` is a file in the theme's `out/` directory |
| `parentTheme` | Id of the parent theme: makes this a [child theme](Childtheme.md) |
| `parentVersions` | List of the parent versions that this child works with |
| `templateEngine` | `twig` or `smarty` |
| `settings` | The theme settings. Same structure as module settings: `group`, `name`, `type` (`bool`, `str`, `num`, `arr`, `aarr`, `select`), `value`, `constraints` |

Theme settings are written to the database when the theme is activated. Read them with
`Registry::getConfig()->getConfigParam('sPrimaryColor')` or, in a template, through the view
config.

The labels of the settings are in `<lang>/theme_options.php`:

```php
<?php

$aLang = [
    'charset' => 'UTF-8',

    'SHOP_THEME_GROUP_colors'          => 'Colors',
    'SHOP_THEME_sPrimaryColor'         => 'Primary color',
    'HELP_SHOP_THEME_sPrimaryColor'    => 'Main color of buttons and links.',
    'SHOP_THEME_sDefaultListDisplayType'      => 'List display',
    'SHOP_THEME_sDefaultListDisplayType_grid' => 'Grid',
    'SHOP_THEME_sDefaultListDisplayType_line' => 'List',
];
```

The idents are `SHOP_THEME_GROUP_<group>`, `SHOP_THEME_<name>`, `HELP_SHOP_THEME_<name>` and
`SHOP_THEME_<name>_<option>`.

### Language files

`<lang>/lang.php` holds the texts of the theme. Every file named `<lang>/*_lang.php` is loaded as
well. The shop loads, in this order: the shop's own translations, the theme, the child theme,
the files of active modules, and last the `cust_lang.php` files of the theme and the child
theme. A later file wins. See {ref}`Child theme <childtheme-override-translations>`.

## Template blocks

Modules extend a theme's templates through blocks. In a Smarty theme a block is
`[{block name="footer_main"}]...[{/block}]`, in a Twig theme `{% block footer_main %}...{% endblock %}`.
Every block in a theme template is an extension point for modules, and a block name is part of
the theme's interface: renaming one breaks modules. O3-Theme 2.x keeps the 1.x block names; its
`CHANGELOG.md` lists the exceptions. See [Module templates](ModuleTemplates.md).

When you write a theme, put a block around every region that a module may reasonably want to
change, and keep the names stable between releases.

## Activate a theme

```bash
php o3 theme:list
php o3 theme:activate o3-theme
php o3 theme:deactivate my-child
```

Or in the admin: *Extensions → Themes*, select the theme, *Activate*. Activation checks the
theme (for a child: that the parent exists and that the parent's version is in `parentVersions`),
sets `sTheme` (and `sCustomTheme` for a child) and writes the theme settings.
`theme:activate` without an id re-applies the settings of the current theme.

`sTheme` is the base theme; `sCustomTheme` is the child theme on top. For a child theme, the shop
looks for every file in the child first, then in the parent.

(themes-build-the-assets)=

## Build the assets

O3-Theme 2.x compiles its CSS and JavaScript from `build/` with Gulp. You need Node.js 22.13 or
newer.

```bash
cd <path of the theme>
npm install
npm run build          # production build, minified, PurgeCSS off
npm run watch          # development: rebuilds and clears the shop's template cache on change
npm run build:purge    # production build with PurgeCSS
```

PurgeCSS is off by default. O3-Theme is a base for child themes, modules and CMS content that
add classes at runtime, which a static scan can not see; opt in only if you review the safelist
in `gulpfile.js`. While you develop, switch the shop out of productive mode so that it loads the
unminified `main.css`.

The theme has checks for its Twig templates, run from the theme directory:

```bash
php build/lint-twig.php                  # escaping lint over tpl/
php build/check-block-parity.php main .  # every 1.x block exists in the Twig templates
docker exec -w /var/www/html/source/Application/views/o3-theme <shop container> php build/compile-twig.php
```

The last one boots the shop to compile every template, so it runs in the shop container.

Wave is built with Grunt (`grunt` in the theme directory).

## Admin child theme

The admin theme can be overridden file by file, without changing the shop. Create a theme
directory (in the public layout a package of type `oxideshop-theme`) with the same structure as
`admin` (templates in `tpl/`, language files, assets in `out/`) and put the files you want to
change in it. Name it in the setting `sAdminCustomTheme`, in `.env`:

```bash
O3SHOP_CONF_ADMINCUSTOMTHEME="my-admin"
```

The stock admin templates request their CSS, JavaScript and images by file name, so a file with
the same name in the child theme replaces it. A CSS file of the child that wants the stock
styles has to import them (`@import` paths resolve relative to the child folder), or bring its
own rules.
