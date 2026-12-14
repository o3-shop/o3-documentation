# New Installation

This page describes the installation of **O3-Shop 2.0**. The steps for 1.7 are at the [end of the page](#install-1-7).

```{note}
2.0 is in beta (`v2.0.0-beta3`). Install it on a test system first.
```

You can install the shop in two ways. Both start the same:

1. [Create the database](#create-database)
2. [Provide the shop files](#provide-shop-files)
3. [Set up the web server](#configure-apache)
4. Then either run the [web setup wizard](#run-web-setup) or the [command line install](#cli-install).

Just want to look at the shop? Start the [demo Docker image](DemoImage.md) instead.

(create-database)=

## Create database

O3-Shop requires a MySQL or MariaDB database to store items, categories, customer and order data and other information. See the [System Requirements](SystemRequirements.md) for the supported versions.

Most web hosts offer database access via a web-based application, as e.g. phpMyAdmin. If you need help with this, please contact your hosting partner or Internet Service Provider (ISP).

Create a new database. You can choose the name of the database freely, for example `o3_shop`. If the database user is allowed to create databases, you can skip this: the setup creates the database if it does not exist.

(provide-shop-files)=

## Provide shop files

The shop files are provided by Composer. The shop files are stored in a subdirectory that is specified in the command with **my-shop**. This is based on the directory in which the command is issued in the terminal window. The parameter **--no-dev** is specified if the development-related files are not needed.

Open a terminal window and navigate to the directory that should contain the project.

Install the shop executing the Composer command:

```
composer create-project --no-dev o3-shop/o3-shop my-shop v2.0.0-beta3
```

```{note}
Use a different version to install a different release. All releases are listed at <https://github.com/o3-shop/o3-shop/releases>.
```

After Composer has finished its work, the new directory named *my-shop* exists. This is the root directory of the project. New projects use the **public layout**:

| Path | Content |
|---|---|
| `public/` | Web server document root: entry points, `.htaccess`, `out/` (pictures, media, theme assets), `Setup/` until the shop is installed |
| `config/` | Optional `bootstrap.custom.php` |
| `.env` | Database, URLs, paths and all other settings |
| `packages/` | Your own modules, themes and libraries |
| `var/` | Logs (`var/log`), compiled templates (`var/tmp`), module configuration, links to modules and themes |
| `vendor/` | The shop, its themes and its modules, installed by Composer |

See [Public layout](../Configuration/PublicLayout.md) for details.

(adjusting-file-and-directory-permissions)=

## Adjust file and directory permissions

The HTTP server requires read and write access for the following directories and their subdirectories at runtime:

- `/var/`
- `/public/out/pictures/`
- `/public/out/media/`
- `/public/out/downloads/`
- `/public/export/`

In addition, the CLI user (Command Line Interface) also needs read and write access for the directory `/var/`.

For the web-based setup, the HTTP server must also have write access to the following directory and files:

- `/public/Setup`
- `/public/.htaccess`
- `/.env`

The command line install does not need these.

(configure-apache)=

## Configure Apache

The document root of the virtual host must point to the ***public*** directory of the project. Apache must follow symlinks and read `.htaccess` files:

```
<VirtualHost *:80>
    ServerName shop.example.com
    DocumentRoot /var/www/my-shop/public

    <Directory /var/www/my-shop/public>
        Options +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

The module `mod_rewrite` must be enabled.

(run-web-setup)=

## Run web-based setup application

Open a browser and go to `www.yourshopurl.com/Setup`.

Replace `www.yourshopurl.com` with the URL where your O3-Shop will be accessible.

![O3-Shop Setup](../../assets/setup_1.jpg)

### System Requirements

Colored symbols indicate whether the system requirements are met:<br>
![](../../assets/install_pass.png) The prerequisite is fulfilled.<br>
![](../../assets/install_pmin.png) The prerequisite is not completely fulfilled, tough the shop can be installed.<br>
![](../../assets/install_fail.png) The prerequisite is not fulfilled, the shop can't be installed.<br>
![](../../assets/install_null.png) The prerequisite could not be checked.

- Select the language for the installation. This selection only has influence on the language of the setup application, not on the shop installation itself.
- Make sure that all system requirements are fulfilled in order to install the O3-Shop and operate without issues. In case of configuration problems, contact your hosting partner or Internet Service Provider (ISP).

### Welcome

Set the main delivery country and the shop language. You can add more delivery countries and/or languages after installation in the shop admin.

### Licence conditions

Check the licence conditions and accept as requisite to install the shop.

### Database

Create a database or integrate an existing database.

**Database server hostname or IP address**

- If the database and web server are on the same server, leave the default value localhost. This is the default for most shops.
- If your database is outsourced, enter the host name or IP address of your database server. If you need to specify a port, it is placed after the host name and a colon (host name:port).

**Database server TCP Port**

The TCP port, usually 3306.

**Database name**

Enter the name of the shop's database.

**Database user name** and **database password**

Enter the access data for the database.

**Demodata**

Decide whether you want to install the shop pre-configured with sample items.

Demodata is recommended if you want to familiarise yourself with the shop in a test installation first.

You can delete the demodata at any time if you want to fill the shop with your own articles.

If you specified a none-empty database, you will be asked if setup should continue and all previous data will be erased.

### Directory & Login

If necessary, the directory settings can be adjusted:

**Shop URL**:
The URL your eShop will be accessible.

**Directory for O3-Shop**:
The internal path of the shop's document root on the server (e.g. `/var/www/my-shop/public/`).

**Directory for temporary data**:
The internal path for the shop's temporary files, e.g. for Smarty or SEO cache (e.g. `/var/www/my-shop/var/tmp/`).

Provide the admin user login data for the shop's administration area.

**Administrator email** and **Administrator password**:
Enter the administrator's email address and password. The password needs at least 6 characters. Use this data to log in to the administration area after the setup.

The wizard writes your input into the file `.env`. See [Configuration with .env](../Configuration/EnvFile.md).

### Complete installation

**Setup directory.** After successful installation, the `/Setup` directory is automatically deleted. This is to prevent the setup from being called up again at a later time. Check whether the deletion of the directory was successful (`public/Setup` must not exist). You can keep it with `O3SHOP_CONF_DELSETUPDIR=0`, but you should not.

**`.env` file.** The wizard sets `.env` to read-only. Verify it. If not, execute:

```
chmod 0444 .env
```

The web server needs to read `.env`, but must not be able to change it.

(cli-install)=

## Install on the command line

:::{note}
Available from 2.0.0-beta4 ([o3-shop/shop-ce#369](https://github.com/o3-shop/shop-ce/pull/369)). Not in `v2.0.0-beta3`: use the web setup there.
:::

`php o3 shop:install` does what the web wizard does, without a browser: it creates the database if it is missing, imports the schema and data, runs the migrations, saves language and country, writes the admin user, regenerates the database views, activates the theme and clears the cache. It is made for deployments and CI.

1. Open `.env` in the project root and fill in the values that still hold a placeholder like `<dbHost>`:

   ```
   O3SHOP_CONF_DBHOST="localhost"
   O3SHOP_CONF_DBPORT="3306"
   O3SHOP_CONF_DBNAME="o3_shop"
   O3SHOP_CONF_DBUSER="o3_shop"
   O3SHOP_CONF_DBPWD="secret"
   O3SHOP_CONF_SHOPURL="https://shop.example.com/"
   O3SHOP_CONF_SHOPDIR="/var/www/my-shop/public/"
   O3SHOP_CONF_COMPILEDIR="/var/www/my-shop/var/tmp/"
   ```

   The command stops when one of the host, port, name, user, URL or directory values is empty or still a placeholder. The database password is not checked, so a missing password fails at the connection.

2. Check the setup:

   ```
   php o3 shop:doctor
   ```

3. Install:

   ```
   php o3 shop:install --admin-email=admin@example.com --demodata
   ```

   The command asks for the admin password. To give it in the call (it is then visible in the process list and your shell history), add `--admin-password=...`.

| Option | Meaning | Default |
|---|---|---|
| `--admin-email` | Login of the admin user. Required. | |
| `--admin-password` | Password of the admin user, at least 6 characters. Asked for when omitted. | |
| `--demodata` | Install the demo data instead of the initial data. Needs the package `o3-shop/shop-demodata-ce`. | off |
| `--lang` | Default shop language, 2-letter code | `de` |
| `--country` | Delivery country, ISO alpha-2 code | `DE` |

Every step prints `✔` or `✖`. The command stops at the first failure.

- It creates the database if it does not exist. It never drops a database, and it refuses a database that already holds a shop (it finds the table `oxshops`).
- If a step after the first fails, the database is only partly installed. Drop it, fix the error and run the command again.
- If only the theme activation fails, the command continues. Activate a theme in the admin.

:::{attention}
The command does not remove `public/Setup`, does not set `.env` to read-only and does not write `RewriteBase` into `public/.htaccess`. Do this by hand when needed:

```
rm -rf public/Setup
chmod 0444 .env
```

If the shop lives in a subdirectory of the host, set the `RewriteBase` line in `public/.htaccess` to that directory.
:::

When it is done, the command prints the shop URL, the admin URL (`<shop URL>/admin/`) and the login.

(install-1-7)=

## Installing O3-Shop 1.7

The steps for 1.7 differ in these points. All other steps are the same as above.

**Shop files.** Install the shop executing the Composer command (use Composer 2.2):

```
composer create-project --no-dev o3-shop/o3-shop your_project_name ~1.7.0
```

- `~1.7.0` is the latest official release of the 1.7.x branch
- leave empty for the latest official release

1.7 uses the legacy layout: Composer copies the shop into the directory `source/` of the project.

**Permissions.** The HTTP server requires read and write access for the following directories and their subdirectories at runtime:

- `/source/export`
- `/source/log/`
- `/source/out/pictures/`
- `/source/out/media/`
- `/source/tmp/`
- `/var/`

In addition, the CLI user also needs read and write access for the directory `/var/`.

For the web-based setup, the HTTP server must have write access to the following directory and these files:

- `/source/Setup`
- `/source/config.inc.php`
- `/.env`
- `/source/.htaccess`

**Apache.** The document root of Apache must point to the ***/source*** directory of the main directory.

**Setup.** Open `www.yourshopurl.com/setup`. The directory for O3-Shop is e.g. `/var/www/your_project_name/source/`, the directory for temporary data `/var/www/your_project_name/source/tmp/`. After the setup the directory `/setup` is deleted.

Also verify that the files `source/config.inc.php` and `.env` are set to read-only. If not execute:

```
chmod 0444 source/config.inc.php
chmod 0444 .env
```

To move this shop to 2.0 later, see [Update from 1.7 to 2.0](UpdateTo2.md).
