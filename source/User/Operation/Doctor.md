# Health check with shop:doctor

`php o3 shop:doctor` checks the setup of the shop from the command line. It changes nothing and needs no running shop and no web server, so it also works on a shop that does not start. Run it after an install, after a move to another server and before an update. [`shop:update`](UpdateShop.md) runs it first.

:::{note}
Available from 2.0.0-beta4 (o3-shop/shop-ce#364).
:::

```
php o3 shop:doctor
```

Example:

```
✔ PHP: PHP 8.2.36
✔ .env: /var/www/html/.env
✔ Database: 'o3shop' at db:3306
✔ Directories: All writable.
! Layout: Legacy source/ layout. vendor/o3-shop/shop-ce/bin/convert-to-public-layout.php converts it (see UPGRADE-2.0-BETA.md).
```

`✔` is fine, `!` is a warning, `✖` is an error. The exit code is `1` if there is any `✖`, else `0`. A warning alone gives `0`.

## The checks

| Check | Error | Warning |
|---|---|---|
| PHP | PHP older than 8.2, or one of the extensions `pdo_mysql`, `gd`, `intl`, `mbstring`, `json`, `curl` is missing | |
| `.env` | The file is missing or not readable. One of `O3SHOP_CONF_DBHOST`, `O3SHOP_CONF_DBPORT`, `O3SHOP_CONF_DBNAME`, `O3SHOP_CONF_DBUSER`, `O3SHOP_CONF_SHOPURL`, `O3SHOP_CONF_SHOPDIR`, `O3SHOP_CONF_COMPILEDIR` is empty or still a setup placeholder (contains `<`). | The file is writable for group or others (the web server should only read it). The old `config.inc.php` or `cust_config.inc.php` still exists in `source/`: it is no longer read. |
| Database | The database cannot be reached with the credentials from `.env` within 3 seconds. | Skipped when `.env` is not readable. |
| Directories | One of these is missing or not writable: `out/pictures`, `out/media`, `export`, the log directory and the compile directory. | |
| Layout | | The old `source/` layout is in use. `convert-to-public-layout.php` converts it. |

In the public layout the directories are `public/out/pictures`, `public/out/media`, `public/export` and `var`. In the old layout they are `source/out/pictures`, `source/out/media`, `source/export` and `source/log`. The compile directory is the one from `O3SHOP_CONF_COMPILEDIR`.

## What it does not check

- The version of MySQL or MariaDB.
- Whether the web server rewrites URLs, or whether the web server user can write to a directory. The check uses the user that runs the command. Run it as the web server user to see what the shop sees:

  ```
  sudo -u www-data php o3 shop:doctor
  ```

- Whether the GD extension has FreeType support, which the [EU guarantee label](../Admin/GuaranteeLabels.md) needs.

For the running shop, use [`/health`](Monitoring.md) and, in the admin, *Service*, *System health*.
