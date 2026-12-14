# Public layout

```{note}
Applies to **O3-Shop 2.0** (from `v2.0.0-beta3`). Shops of 1.7 use the legacy layout.
```

O3-Shop 2.0 can keep the shop itself, its themes and its Composer modules in `vendor/`. Composer then no longer copies them to `source/`. Only the web server's document root, your settings and your own code live outside `vendor/`.

- **New installations** of 2.0 use the public layout.
- **Updated shops** keep the legacy layout (`source/`) until you [convert them](#convert-to-public-layout).

## The two layouts

| | Public layout | Legacy layout (1.7, and 2.0 updated from 1.7) |
|---|---|---|
| Document root | `public/` | `source/` |
| Shop code | `vendor/o3-shop/shop-ce` | copied to `source/` by Composer |
| Themes and Composer modules | `vendor/`, linked into `var/themes` and `var/modules` | copied to `source/Application/views` and `source/modules` |
| Settings | `.env` | `.env` (2.0) or `source/config.inc.php` (1.7) |
| Log files | `var/log/` | `source/log/` |
| Compiled templates | `var/tmp/` | `source/tmp/` |
| Pictures, media | `public/out/pictures`, `public/out/media` | `source/out/pictures`, `source/out/media` |
| Own modules and themes | Composer packages in `packages/` | `source/modules/`, `source/Application/views/` |

## Directories of the public layout

| Path | Content | In git |
|---|---|---|
| `composer.json`, `composer.lock` | Your shop's packages | yes |
| `packages/` | Your own modules, themes and libraries (Composer path packages) | yes |
| `config/` | `bootstrap.custom.php`, if you use one | yes |
| `.env` | Database, URLs, paths and all other settings | no |
| `public/` | Document root: entry points, `.htaccess`, `out/` (pictures, media, theme assets), `export/` | no (only files you changed) |
| `var/` | Logs (`var/log`), compiled templates (`var/tmp`), module configuration, and the links Composer creates to modules and themes (`var/modules`, `var/themes`) | no |
| `vendor/` | The shop and everything Composer installs | no |

The `.gitignore` of a new project keeps `vendor/`, `var/`, `public/` and `.env` out of git. Commit `.gitignore`, `composer.json`, `composer.lock`, `packages/` and `config/`. If you change a file in `public/` (for example `.htaccess`), un-ignore it in `.gitignore`: `!/public/.htaccess`.

The template also brings its own `.github/`, `docker/demo/` and `LICENSE`, and the install generates `.ide-helper.php`, `.phpstorm.meta.php` and `test_config.yml`. Delete or ignore what you don't need.

## Web server

Point the document root of the virtual host at `public/`. The server must follow symlinks and read `.htaccess` files:

```
DocumentRoot /var/www/my-shop/public

<Directory /var/www/my-shop/public>
    Options +FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

Make these directories writable for the web server:

- `var/`
- `public/out/pictures`
- `public/out/media`
- `public/out/downloads`
- `public/export`

With the `php:*-apache` Docker image, the document root comes from `ENV APACHE_DOCUMENT_ROOT` in your Dockerfile. Set it to `/var/www/html/public` and rebuild the image.

(convert-to-public-layout)=

## Convert a shop to the public layout

Use this for a shop that was updated from 1.7 and still has `source/`.

:::{note}
Do the [update to 2.0](../Installation/UpdateTo2.md) first, including the move of your settings to `.env`. The converter needs `o3-shop/shop-ce` from `v2.0.0-beta3` on. Back up the project directory and the database before you start.
:::

### 1. Preview

The converter changes nothing with `--dry-run`:

```
php vendor/o3-shop/shop-ce/bin/convert-to-public-layout.php --dry-run
```

Options: `--dry-run` and `--root=<dir>` (the project root, default: the current directory).

Your own code moves into packages. The module path stays the same, so module ids, settings and activation do not change:

- every module in `source/modules` that Composer did not install moves to `packages/<vendor>/<module>/`;
- every own theme moves to `packages/local/<theme>/`, its assets from `source/out/<theme>` to the theme's `out/`;
- every own directory directly in `source/` that your `composer.json` autoloads from (a shared library) moves to `packages/local/<dir>/`.

Each package gets a `composer.json` (an existing one is kept and completed). The autoload entries of your root `composer.json` that point into these directories move into the package's own `composer.json`. The root `composer.json` gets the path repository `packages/*/*`, requires every package with `@dev`, and opts into the layout with `"extra": {"oxideshop": {"layout": "public"}}`.

Project files move too:

- `bootstrap.custom.php` to `config/`
- the logs to `var/log/`
- pictures, media, downloads, `export/` and `.well-known/` to `public/`
- your `.htaccess`, `robots.txt`, `favicon.ico` and `offline.html` to `public/`
- other files and directories of your own in `source/` or `source/out/` (webhook scripts, verification files such as `BingSiteAuth.xml`, `llms.txt`, PDFs) were served from the document root: they move to `public/` and stay in git.

A leftover `config.inc.php` or `cust_config.inc.php` is not read any more and stays in the backup.

The converter also changes `O3SHOP_CONF_SHOPDIR` and `O3SHOP_CONF_COMPILEDIR` in `.env` from `…/source/` and `…/source/tmp/` to `…/public/` and `…/var/tmp/`. Only that part changes, so container paths such as `/var/www/html/source` stay valid. It extends `.gitignore` and renames `source/` to `source.pre-public-layout/`. Nothing is deleted.

Lines marked `! manual` need you:

- files you changed inside a Composer copy (for example a `cust_lang.php` in the wave theme): put them into a child theme or a module of your own;
- files it cannot place (for example `source/modules/functions.php`: move its code into `config/bootstrap.custom.php`).

It also lists your code (packages, scripts moved to `public/`, and your own directories such as `cronjobs/`) that builds paths which change. The shop base path (`getShopBasePath()`, `sShopDir`) is now `public/`. Paths into `out/`, `export/`, `modules/` and `../` still work and are not listed. `log/` and `tmp/` (now in `var/`), `bootstrap.php`, `source/` and `__DIR__`-relative climbs (`../../../`) need a look.

### 2. Convert

Run the converter, then install your packages. This also publishes `public/` and links themes and modules. The converter prints the exact command for your packages:

```
php vendor/o3-shop/shop-ce/bin/convert-to-public-layout.php
composer update acme/hello local/acmelib      # your packages, as printed
vendor/bin/oe-console oe:cache:clear
```

### 3. Switch the web server

Point the document root at `public/`, as described [above](#web-server). Make the writable directories writable for the web server.

Until you switch, Apache answers every request with 404, because `source/` is gone.

### 4. Check and commit

Check the storefront, the admin, and that your modules are still active. Then commit: `source/` leaves the repository and `packages/` comes in (git records your module files as moved). Delete `source.pre-public-layout/` and the `*.pre-public-layout.bak` files.

### Go back

Restore the backup of the project directory you made before the conversion and point the document root at `source/` again. The converter also moved your own modules, uploads and config files, so renaming `source.pre-public-layout/` back is not enough.

## Your own modules and themes

In the public layout your own modules and themes are Composer packages in `packages/<vendor>/<name>/`:

```json
{
  "name": "acme/hello",
  "type": "oxideshop-module",
  "autoload": { "psr-4": { "Acme\\Hello\\": "src/" } },
  "extra": { "oxideshop": { "target-directory": "acme/hello" } }
}
```

```
composer require acme/hello:@dev
```

Composer links the package into `vendor/` and `var/modules/acme/hello`. Changes in `packages/` take effect immediately. Only a change to the package's own `composer.json` needs `composer update acme/hello`. A child theme works the same way with `"type": "oxideshop-theme"` and its assets in `out/`.

From 2.0.0-beta4, `php o3 make:module acme/hello` and `php o3 make:theme acme/mytheme` create such a package for you. See [Console tooling commands](../Operation/ConsoleToolingCommands.md).

**What changes for modules you wrote yourself:**

- They need a `composer.json` (the converter writes it) and are autoloaded through it. The root `composer.json` no longer lists their namespaces, so `composer install --no-dev` works.
- Code that builds paths into the shop (`OX_BASE_PATH . 'Application/...'`, `__DIR__ . '/../../../...'`, `source/...`) breaks: the shop lives in `vendor/o3-shop/shop-ce/source`. Use the shop's API (`Config::getViewsDir()`, `ViewConfig::getModulePath()`/`getModuleUrl()` and the like) instead.
- Patches to shop files (for example a script that edits `source/bootstrap.php`) have no copy to patch any more. Put your code into `config/bootstrap.custom.php`.
- Do not commit Composer modules or patched copies of them. A patch for a third-party module belongs in your build after `composer install`, or in a module of your own that extends it.
