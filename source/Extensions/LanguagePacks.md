# Language packs

O3-Shop ships with German and English. A **language pack** adds another language, for example
French, as a module: it provides the translations of the shop, of the theme and of the admin for
that language. No shop file is changed, and the pack is updated and activated like any module.

:::{note}
Available from 2.0.0-beta4 (o3-shop/shop-ce#364). In 2.0.0-beta3 create the module by hand, with
the file layout described below.
:::

## How a pack provides a language

The shop loads language files for the active language in a fixed order; a later file overrides
an earlier one:

1. the shop's translations, `Application/translations/<lang>/`,
2. the translations of the theme, `<theme>/<lang>/`, and of the child theme,
3. the language files of every **active module**:
   `Application/translations/<lang>/*_lang.php` for the storefront and
   `Application/views/admin/<lang>/*_lang.php` for the admin,
4. the `cust_lang.php` files of the theme and the child theme.

A language pack is a module that brings the files of step 3 for a language the shop does not know.
For a language the shop already has, the same mechanism lets a module override single texts.

## Create a pack

```bash
php o3 make:lang fr
```

The command copies a complete language from the shop into a new module package
`packages/local/lang-fr/` (module id `lang_fr`), adds the path repository to the project's
`composer.json` and runs `composer require local/lang-fr:@dev`. Options:

| Option | Meaning |
|---|---|
| `--from=<code>` | The language to copy. Default `en` |
| `--theme=<theme id>` | Also copy the translations of this theme, for example `--theme=o3-theme` |
| `--no-require` | Only write the files; run `composer require local/lang-fr:@dev` yourself |

Files that the command writes, for `make:lang fr --theme=o3-theme`:

| Copied from | To |
|---|---|
| shop: `Application/translations/<from>/lang.php` | `Application/translations/fr/shop_lang.php` |
| shop: `Application/translations/<from>/translit_lang.php` | `Application/translations/fr/translit_lang.php` |
| shop: `Application/views/admin/<from>/lang.php` | `Application/views/admin/fr/admin_lang.php` |
| shop: `Application/views/admin/<from>/help_lang.php` | `Application/views/admin/fr/help_lang.php` |
| theme: `<theme>/<from>/lang.php` (with `--theme`) | `Application/translations/fr/theme_o3-theme_lang.php` |

In every copy, `$sLangName` is set to the language code. The package also contains a
`composer.json` (type `oxideshop-module`, target directory `local/lang-fr`), a `metadata.php`
with the id `lang_fr` and a `README.md`.

## Translate

Edit the copied files and translate the values. Keep the keys, the placeholders and the HTML:

```php
<?php

$sLangName = 'Français';

$aLang = [
    'charset' => 'UTF-8',

    'ADD_TO_CART' => 'Ajouter au panier',
    // ...
];
```

- `$sLangName` is the name of the language shown in the admin.
- `translit_lang.php` holds `$aSeoReplaceChars`, the characters that are replaced in SEO URLs.
  Adapt it for the letters of the language.
- If your theme or a module has its own texts for the language, add them in more `*_lang.php` files in the
  same directories, or in the module's own translation directories.

A pack contains the texts of the shop version it was made from. When the shop or the theme adds
keys later, they are missing in the pack until you add them: compare the new language files of
the shop with the pack after each update.

## Activate

```bash
php o3 module:activate lang_fr
```

Then tell the shop about the language: in the admin, *Master Settings → Languages*, add the
language with its code (`fr`) and a name, and activate it. `make:lang` does not write the language
list itself, because that needs the database.

Check the storefront in the new language, the checkout and the e-mails, and the admin (the admin
language is chosen at login).

## Share a pack

Move `packages/local/lang-fr` into its own repository, give the package a name of your own
(`acme/lang-fr`) and require it from there. The pack stays a normal module; see
[Writing a module](WritingModules.md) and [Module versioning](../Developer/ModuleVersioning.md).
