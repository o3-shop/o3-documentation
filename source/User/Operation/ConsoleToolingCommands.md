# Tooling commands

These commands start no shop, so they work without a database. See [The php o3 console](Console.md) for how to start the console.

:::{note}
Available from 2.0.0-beta4 (o3-shop/shop-ce#364). `shop:install`, `shop:maintenance` and `ide-helper` from o3-shop/shop-ce#369.
:::

## shop:doctor

Checks PHP, `.env`, the database, the directories and the layout. It changes nothing. Details: [Health check with shop:doctor](Doctor.md).

```
php o3 shop:doctor
```

Exit code: `1` if a check failed, else `0`. Warnings do not change the exit code.

## shop:update

Updates the shop in maintenance mode: doctor, `composer update`, migrations, database views, cache clear. Details: [Update the shop with shop:update](UpdateShop.md).

```
php o3 shop:update [--dry-run] [--no-composer]
```

| Option | Meaning |
|---|---|
| `--dry-run` | Run the doctor and print the steps. Nothing else runs. |
| `--no-composer` | Skip `composer update`. Use it when you updated the files yourself. |

Exit code: `1` if the doctor or a step failed.

## shop:maintenance

Switches the storefront maintenance page on or off. The admin keeps working. Details: [Maintenance mode](MaintenanceMode.md).

```
php o3 shop:maintenance [on|off|status]
```

| Argument | Meaning |
|---|---|
| `on` | Create the flag `var/maintenance`. |
| `off` | Remove it. |
| `status` | Show the state (default). |

Exit codes: `0` success, `1` the flag file cannot be written or removed, `2` unknown state.

## shop:install

Installs the shop into the database, like the setup wizard, but from the command line. It reads the database settings from `.env`, so create `.env` first (see [New installation](../Installation/NewInstallation.md)).

```
php o3 shop:install --admin-email=<email> [--admin-password=<password>] [--demodata] [--lang=de] [--country=DE]
```

| Option | Meaning |
|---|---|
| `--admin-email` | Login of the admin user. Must be a valid email address. |
| `--admin-password` | Password of the admin user, at least 6 characters. Asked for, hidden, if you leave it out. |
| `--demodata` | Install the demo data instead of the initial data. Needs the package `o3-shop/shop-demodata-ce`. |
| `--lang` | Default shop language, a two-letter code. Default `de`. |
| `--country` | ISO alpha-2 code of the delivery country. Default `DE`. |

Steps, in this order: database (created if missing), schema, initial data (with `--demodata`: migrations, demo data, demo data assets), migrations, shop settings, admin user, database views, theme activation, cache clear. Each step is printed with a check mark. At the end it prints the shop URL, the admin URL and the login.

It never drops anything. If the database already holds a shop (the table `oxshops` exists), it stops and changes nothing. If a step fails, the later steps do not run, and you must drop the half installed database before you try again. A failed theme activation is only a warning: activate a theme in the admin.

Exit code: `1` on bad options, a failed `.env` check, no connection to the database server, or a failed step.

```
php o3 shop:install --admin-email=admin@example.com --lang=en --country=DE
```

## ide-helper

Generates the IDE helper file for the shop classes. It does nothing, and exits with `0`, if the package `o3-shop/shop-ide-helper` is not installed (add `-v` to see the message). This is what `composer install` runs for developers.

```
php o3 ide-helper
```

## make:module

Creates a module package in `packages/<vendor>/<name>/`. See also [Developer documentation](../../Extensions/Modules.md).

```
php o3 make:module <vendor>/<name> [--namespace=<Vendor\Name>] [--title=<title>] [--no-require]
```

| Argument or option | Meaning |
|---|---|
| `name` | Package name, lowercase, like `acme/hello`. |
| `--namespace` | PHP namespace. Default: the vendor and name in StudlyCase, here `Acme\Hello`. |
| `--title` | Module title. Default: made from the name. |
| `--no-require` | Do not run `composer require`. |

It writes `composer.json` (type `oxideshop-module`), `metadata.php` (id `acme_hello`, version `1.0.0`), an empty `services.yaml`, `src/`, German and English language files for the storefront and the admin, and a `README.md`. Then it adds the path repository `packages/*/*` to the root `composer.json` if it is missing and runs `composer require acme/hello:@dev`.

It refuses to write into an existing directory. The last line tells you the next step:

```
php o3 module:activate acme_hello
```

In the old `source/` layout, Composer copies the package into `source/`. Changes then need `composer update acme/hello`. The command warns about this. The public layout avoids it, see [Update from 1.7 to 2.0](../Installation/UpdateTo2.md).

## make:theme

Creates a child theme package in `packages/<vendor>/<name>/`.

```
php o3 make:theme <vendor>/<name> [--parent=o3-theme] [--title=<title>] [--no-require]
```

| Argument or option | Meaning |
|---|---|
| `name` | Package name. The theme id is the name part: `acme/mytheme` gives the theme `mytheme`. |
| `--parent` | Id of the parent theme. Default `o3-theme`. It must be installed. |
| `--title` | Theme title. Default: made from the id. |
| `--no-require` | Do not run `composer require`. |

It writes `composer.json` (type `oxideshop-theme`), `theme.php` with the parent and its version, `tpl/`, `out/`, `de/lang.php`, `en/lang.php` and a `README.md`. Next step:

```
php o3 theme:activate mytheme
```

## make:lang

Creates a language pack as a module package in `packages/local/lang-<code>/`, copied from an existing language. You translate the files afterwards.

```
php o3 make:lang <code> [--from=en] [--theme=<theme-id>] [--no-require]
```

| Argument or option | Meaning |
|---|---|
| `code` | The new language code, like `fr` or `pt_br`. |
| `--from` | The language to copy. Default `en`. |
| `--theme` | Copy the translations of this theme too. |
| `--no-require` | Do not run `composer require`. |

The module id is `lang_<code>`. The shop texts, the transliteration file and the admin texts (and help texts) are copied. After that:

1. Translate the files in `packages/local/lang-<code>/Application/`.
2. Activate the module: `php o3 module:activate lang_<code>`.
3. Add the language in the admin, under Master Settings, Languages. The command does not write the language list, because that needs the database.
