# Shop commands

These commands boot the shop. They need a working `.env` and, apart from `list` and `help`, a database. Each one also runs under its old `oe:*` name, see [The php o3 console](Console.md).

## Modules

### module:activate

Activates a module in the current shop.

```
php o3 module:activate <module-id>
```

| Argument | Meaning |
|---|---|
| `module-id` | The module id from its `metadata.php`. |

Exit code: `0`, also if the module is unknown or already active. Read the output.

### module:deactivate

```
php o3 module:deactivate <module-id>
```

Same argument and exit code as `module:activate`.

### module:install-configuration

Reads the configuration of a module (its `metadata.php` and `services.yaml`) into the project configuration. A configuration that already exists is overwritten. For shops where the module is active, the stored module settings are refreshed.

```
php o3 module:install-configuration <module-source-path> [<module-target-path>]
```

| Argument | Meaning |
|---|---|
| `module-source-path` | Where the module is, for example `vendor/acme/hello`. |
| `module-target-path` | Where the module sits in the shop, for example `source/modules/acme/hello`. Optional if the source path is already below `source/modules`. |

It saves a backup of the shop configuration before it writes, restores it if the install or the refresh fails, and removes it after a clean run.
Exit code: `1` if the install or the refresh failed, else `0`. Scripts must check it.

### module:uninstall-configuration

Removes the configuration of a module from the project configuration.

```
php o3 module:uninstall-configuration <module-id>
```

### module:apply-configuration

Applies the project configuration of all installed modules to all shops: a module that is configured is activated (or, if it is active, activated again), a module that is no longer configured is deactivated. Takes no arguments. Use it after you deploy the configuration files. Errors are printed per module; the exit code stays `0`.

```
php o3 module:apply-configuration
```

### module:rebuild-configuration

Rebuilds the project configuration from the modules on disk. A module whose `metadata.php` no longer exists is removed from the configuration. The settings of the other modules stay.

```
php o3 module:rebuild-configuration [--dry-run]
```

| Option | Meaning |
|---|---|
| `--dry-run` | Show what would be kept and what would be removed. Writes nothing. |

Exit code: `1` if a module had to be skipped, else `0`.

### module:refresh-settings

Re-applies the installed module configuration to the shop (templates, blocks, controllers, class extensions, events, services) without changing which modules are active. Settings you made in the admin stay. Use it after a module update that added templates or blocks.

```
php o3 module:refresh-settings [<module-id>] [--shop-id=<id>] [--from-metadata]
```

| Argument or option | Meaning |
|---|---|
| `module-id` | One module. Without it, every configured module. |
| `--shop-id` | One shop. Without it, all shops. |
| `--from-metadata` | Read `metadata.php` from the module directory first. Use it when `metadata.php` changed on disk. |

With `--from-metadata` the command saves a backup of the shop configuration first and restores it if anything fails. Only one run at a time can write.
Exit code: `1` if a module was skipped or a refresh failed, else `0`.

### module:check-compat

Checks installed modules, without loading them, for code that breaks or is deprecated in this shop version: overrides PHP rejects, removed classes, old `service:method` factories in `services.yaml`, Smarty access through the template engine. Run it before you update to 2.0.

```
php o3 module:check-compat [<module-id>] [--format=table|json] [--strict]
```

| Argument or option | Meaning |
|---|---|
| `module-id` | One module. Without it, every installed module. |
| `--format` | `table` (default) or `json`. |
| `--strict` | Exit with `1` on warnings too. |

Exit code: `1` if there are errors (or warnings with `--strict`), else `0`.

### oe:module:reset-configurations

Removes the project configuration and installs it again. It comes from the developer tools, so it exists only where they are installed, and it has no short name.

## Themes

### theme:list

Lists the installed themes with id, title, version, parent and whether they are active.

```
php o3 theme:list
```

### theme:activate

Activates a theme and writes the defaults from its `theme.php` into the shop configuration. Without an id it activates the configured theme again, which is how you apply new `theme.php` defaults.

```
php o3 theme:activate [<theme-id>]
```

Exit code: `1` if the theme cannot be activated.

### theme:deactivate

Deactivates a child theme. The storefront falls back to its parent theme. A base theme cannot be deactivated: activate another theme instead.

```
php o3 theme:deactivate <theme-id>
```

Exit code: `1` on failure.

## Cache

### cache:clear

Deletes the contents of the compile directory (`O3SHOP_CONF_COMPILEDIR`): compiled templates, the Twig cache and the compiled container.

```
php o3 cache:clear
```

## Database

### migrate:status

Read-only. Shows the current and the latest applied migration, how many are applied and which are pending.

```
php o3 migrate:status
```

Exit code: `0`.

### migrate:verify

Checks after a migration: the tracking table `oxmigrations_ce` exists, no migration is pending, the database views exist and can be read, and `composer.lock` holds no `oxid-esales/*` packages.

```
php o3 migrate:verify
```

Exit code: `1` if one check fails. Use it in deployment scripts. To run the migrations, see [Everyday tasks on the command line](CommandLineTasks.md).

## Users

### user:create

Creates a user and activates it.

```
php o3 user:create <username> [--password=<password>] [--role=admin|customer]
```

| Argument or option | Meaning |
|---|---|
| `username` | The login name, normally an email address. |
| `--password` | The password. Without it the command asks, with hidden input. |
| `--role` | `admin` (default, may log in to the admin) or `customer` (storefront). |

A customer created this way has no name or address. Use the registration in the storefront when you need those.

| Exit code | Meaning |
|---|---|
| `0` | The user was created. |
| `1` | The username exists already. |
| `2` | The password is empty. |
| `3` | The insert failed. |
| `4` | Unknown role. |

:::{attention}
A password on the command line stays in the shell history and shows in the process list. Leave `--password` out to type it hidden.
:::

### user:change-password

Sets a new password for an existing user. Use it when the admin login is lost.

```
php o3 user:change-password <username> [--password=<password>]
```

| Exit code | Meaning |
|---|---|
| `0` | The password was changed. |
| `1` | The user does not exist. |
| `2` | The password is empty. |

## Templates

### template:check

Checks that every template and translation the §356a revocation feature needs is in place for the active shop, theme and active languages. It reports the same list as the admin when it blocks the activation of the revocation form. See [Revocation button](../Admin/Revocation.md).

```
php o3 template:check
```

Exit code: `1` if something is missing, with the path and a hint for each item, else `0`.

## Commands from modules

Modules can add their own commands. They show in `php o3 list` under their own names.
