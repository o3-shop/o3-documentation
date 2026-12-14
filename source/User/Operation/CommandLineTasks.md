# Everyday tasks on the command line

Short recipes. Run them in the project directory. The full list of commands: [The php o3 console](Console.md).

:::{note}
The `php o3` commands are available from 2.0.0-beta4. In `v2.0.0-beta3` and in 1.7 write `vendor/bin/oe-console` and the `oe:` names, for example `vendor/bin/oe-console oe:cache:clear`.
:::

## Check the setup

```
php o3 shop:doctor
```

See [Health check with shop:doctor](Doctor.md).

## Clear the cache

```
php o3 cache:clear
```

It deletes the contents of the compile directory. Do it after you change a template, a module or `.env`, after an update, and when a change in a module does not show. The shop builds the cache again on the next request, so the first page loads slower.

Without the console, you can empty the compile directory by hand: `var/tmp` in the public layout, `source/tmp` in the old layout. Keep the directory itself and its `.htaccess`.

## Activate and deactivate a module

```
php o3 module:activate acme_hello
php o3 module:deactivate acme_hello
```

The module id is in the `metadata.php` of the module. The command prints an error for an unknown id, but exits with `0`.

If a new module does not appear, or a changed `metadata.php` is not picked up:

```
php o3 module:refresh-settings acme_hello --from-metadata
```

To apply the module configuration files that you deployed with your code:

```
php o3 module:apply-configuration
```

To check modules before an update to 2.0:

```
php o3 module:check-compat
```

## Activate a theme

```
php o3 theme:list
php o3 theme:activate o3-theme
```

`theme:activate` without an id applies the defaults of the current theme again. For a child theme, activate the child, not its parent. A child theme in a package is created with `php o3 make:theme acme/mytheme`.

## Create an admin user

```
php o3 user:create admin@example.com --role=admin
```

The command asks for the password. To reset a lost password:

```
php o3 user:change-password admin@example.com
```

Both work without the admin. Use `--role=customer` for a storefront customer.

## Run the database migrations

Migrations change the database structure for a new version. `composer update` and `shop:update` run them for you. To run them by hand:

```
vendor/bin/oe-eshop-db_migrate migrations:migrate
```

To see where you are, and to check the result:

```
php o3 migrate:status
php o3 migrate:verify
```

Back up the database first. Migrations cannot be undone by the shop.

## Regenerate the database views

The shop reads products and categories through database views. Regenerate them after an update and after you add a language or a field:

```
vendor/bin/oe-eshop-db_views_generate
```

The old name `oe-eshop-db_views_regenerate` still exists but is deprecated.

## Maintenance mode

```
php o3 shop:maintenance on
php o3 shop:maintenance off
```

See [Maintenance mode](MaintenanceMode.md).

## Update

```
php o3 shop:update
```

See [Update the shop with shop:update](UpdateShop.md).

## Check the revocation templates

```
php o3 template:check
```

See [Revocation button](../Admin/Revocation.md).
