# Creating a child theme

A child theme is an additional theme on top of an existing one, the parent theme. It takes over
the design and functions of the parent and lets you change single templates, translations and
assets without touching the original. This matters because an update of the parent theme would
otherwise overwrite your changes.

In the shop, the parent is the base theme (`sTheme`) and the child the custom theme
(`sCustomTheme`). For every file the shop looks into the child first and then into the parent,
so the child only contains the files that differ.

## Create the child theme

```bash
php o3 make:theme acme/mytheme
```

The command writes a Composer package to `packages/acme/mytheme/`, adds the path repository
`packages/*/*` to the project's `composer.json` if needed, and runs
`composer require acme/mytheme:@dev`. The theme id is the name part of the package name:
`mytheme`.

:::{note}
Available from 2.0.0-beta4 (o3-shop/shop-ce#364). In 2.0.0-beta3 create the files by hand as
described below.
:::

| Option | Meaning |
|---|---|
| `--parent=<theme id>` | Parent theme. Default `o3-theme`. The parent must be installed |
| `--title=<text>` | Title in the admin. Default: derived from the name |
| `--no-require` | Only write the files; run `composer require acme/mytheme:@dev` yourself |

The generated package:

```text
packages/acme/mytheme/
├── composer.json
├── theme.php
├── README.md
├── tpl/
├── out/
├── de/lang.php
└── en/lang.php
```

Activate it:

```bash
php o3 theme:activate mytheme
```

In the public layout Composer links the package, so changes in `packages/acme/mytheme/` apply at
once (clear the template cache with `php o3 cache:clear` after you change a template). In the
legacy layout every change needs `composer update acme/mytheme`.

## composer.json

A child theme is an extension like a theme, module or component and is a Composer package:

```json
{
    "name": "acme/mytheme",
    "description": "Child theme of O3-Theme",
    "type": "oxideshop-theme",
    "extra": {
        "oxideshop": {
            "target-directory": "mytheme",
            "assets-directory": "out"
        }
    }
}
```

- `type` is `oxideshop-theme` (`o3shop-theme` works as well).
- `target-directory` is the theme id and the name of the theme directory.
- `assets-directory` is the directory of the package that is published to `out/<theme id>/`.
  A file `out/img/logo.svg` in the package is served as `/out/mytheme/img/logo.svg`.

## theme.php

```php
<?php

$aTheme = [
    'id'             => 'mytheme',
    'title'          => 'My Theme',
    'description'    => '',
    'version'        => '1.0.0',
    'author'         => 'acme',
    'parentTheme'    => 'o3-theme',
    'parentVersions' => ['2.0.0-beta1'],
    'templateEngine' => 'twig',
];
```

`parentTheme` and `parentVersions` make the theme a child theme:

- `parentTheme` is the `id` of the parent theme.
- `parentVersions` is a list of parent versions this child works with. **The version of the
  installed parent must be in the list**, character for character, or the activation fails with
  `EXCEPTION_PARENT_VERSION_MISMATCH`. `make:theme` writes the parent's current version. When the
  parent is updated, test the child and add the new version to the list.
- `templateEngine` is inherited from the parent. `make:theme` copies it into the file so that
  it is visible. A child of a Twig theme must be a Twig theme.

The id must be the name of the theme directory, and unique among the themes. As in every theme
you can add `settings` ({ref}`Themes <themes-themephp>`).

## Override templates

Put a template with the same path as the parent's template into the child's `tpl/` directory. The
parent's templates are in its `tpl/` directory:

```text
o3-theme/tpl/
├── layout/
│   ├── footer.html.twig
│   ├── header.html.twig
│   └── ...
└── ...
```

To change the header of a Twig theme, copy `layout/header.html.twig`:

```text
mytheme/tpl/
└── layout/
    └── header.html.twig
```

With the child active, the shop takes `header.html.twig` from the child and everything else, such
as `footer.html.twig`, from the parent. Copy only the templates you really change. For a Smarty
parent the files end in `.tpl`.

A copied template does not follow later changes of the parent. For a small addition prefer a
[module](ModuleTemplates.md) that extends the parent's blocks, and keep copies for real redesigns.

(childtheme-override-translations)=

## Override translations

The files `<lang>/lang.php` of the child are loaded after the parent's, so a key defined there
replaces the parent's text:

```text
mytheme/
├── de/lang.php
└── en/lang.php
```

```php
<?php

$sLangName = 'English';

$aLang = [
    'charset' => 'UTF-8',

    'TRUST_BADGES' => 'Our Trust Badges',
    'SOCIAL_MEDIA' => 'Social Platforms',
];
```

A file `cust_lang.php` in the same directory is loaded last, after the files of the modules, and wins
over everything. Use it for local wording that no module may overwrite. Other files named
`*_lang.php` in the directory are loaded as well.

If a change does not show up, clear the cache:

```bash
php o3 cache:clear
```

## Override assets

Use the same path below the child's `out/` directory as the parent uses below its own. The logo
file of O3-Theme is set by the theme setting `sLogoFile` (default `logo_o3.png`) and lives in
`out/o3-theme/img/` in the parent's package. A child with the `assets-directory` `out` overrides
it with `out/img/logo_o3.png` in its package:

```text
mytheme/out/
└── img/
    └── logo_o3.png
```

The logo now comes from the child, while all other assets still come from the parent. The
stylesheets of O3-Theme are in `out/o3-theme/src/css/`; a child overrides `main.min.css` or
`main.css` the same way, or adds a stylesheet of its own and loads it from a template.

## Rebuild the styles

O3-Theme compiles `main.css` from SCSS (Bootstrap 5) with Gulp. If you want to change SCSS
variables rather than overwrite CSS, take the parent's build files into the child and adjust the
output path in the `gulpfile.js` to the child's `out/` directory:

```bash
cp -r vendor/o3-shop/o3-theme/build packages/acme/mytheme/
cp vendor/o3-shop/o3-theme/gulpfile.js vendor/o3-shop/o3-theme/package.json packages/acme/mytheme/
```

(In the legacy layout the parent is in `source/Application/views/o3-theme/`.) See
{ref}`Themes <themes-build-the-assets>` for the commands. Many child themes do not need this: the
colors and sizes of O3-Theme are theme settings in the admin.

## Before you ship a child theme

- Activate it on a clean shop and check the pages you changed on the start page, a category
  page, the product page, the basket and the checkout.
- Check the e-mails, because they use the theme's templates too.
- Put the parent versions you tested into `parentVersions`.
- Check the modules that matter for your shop; a module's template blocks and extensions apply
  to the child as well, see [Module templates](ModuleTemplates.md).

The repository [o3-shop/o3-child](https://github.com/o3-shop/o3-child) is a small example child theme for the
Smarty line of O3-Theme.
