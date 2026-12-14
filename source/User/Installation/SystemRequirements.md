# System Requirements

You can run O3-Shop on different server systems.

The choice of a suitable hosting package depends, for example, on the number of articles, the expected visitors to the shop and the number of orders.

You have the following options:

- For a small shop with a few hundred articles, a few visitors per month and a manageable order volume, a shared hosting system is sufficient.
- For larger shops, choose a managed server system.
- If the load increases, a server farm with load balancing and a database cluster is recommended.

You will find advice and support in choosing the right system from our hosting partners. They provide solutions specially tailored to the O3-Shop.

---

This page lists the requirements of **O3-Shop 2.0**. The requirements of 1.7 are at the [end of the page](#requirements-1-7).

```{note}
2.0 is in beta (`v2.0.0-beta3`). The values below come from the shop's setup check and its CI.
```

At a glance:

| | O3-Shop 2.0 | O3-Shop 1.7 |
|---|---|---|
| PHP | 8.2 or newer (tested: 8.2, 8.3, 8.4, 8.5) | 7.4, 8.0, 8.1 or 8.2 |
| Database | MySQL 5.5, 5.7, 8.0 / MariaDB 10, 11 (tested: MariaDB 10.11 and 11.8, MySQL 8.0) | MySQL 5.5, 5.7, 8.0 / MariaDB 10 |
| Composer | 2.x | 2.2 only |
| Web server | Apache with `mod_rewrite` | Apache 2.2 or 2.4 with `mod_rewrite` |

## Webserver

- Apache with the module *mod_rewrite*. The shop's rewrite rules are in `.htaccess` files, so the vHost needs `AllowOverride All`.
- With the public layout (new installations of 2.0) the document root is the `public/` directory. Apache must follow symlinks there: `Options +FollowSymLinks`. See [Public layout](../Configuration/PublicLayout.md).

O3-Shop ships `.htaccess` rules only. For other web servers you have to translate them yourself.

A decoder (Zend Guard Loader, ionCube Loader, ...) is not required, as O3-Shop is unencrypted.

:::{hint}
  After the installation you will be taken to the web-based setup of the shop.

  Before you can run the setup, the system checks whether the system requirements are met.

  It is possible that under **Server Configuration** the Apache *mod_rewrite* module is marked as faulty, although you have installed the module.

  One reason for this is often the setting for *AllowOverride* in the Apache configuration of the vHost.
:::

## Database

- MySQL 5.5, 5.7 or 8.0 (any 8.x)
- MariaDB 10 or 11

The setup accepts these versions. The automated tests of 2.0 run on MariaDB 10.11, MariaDB 11.8 and MySQL 8.0. Use one of these for a new shop.

The database user needs sufficient authorisation to be able to create a database during the installation, if it does not already exist. The authorisation must also allow the creation of views.

The transaction isolation level must be left at the default value *REPEATABLE READ* of the InnoDB Storage Engine on the server side.

## PHP

- PHP 8.2 or newer. The setup blocks older versions. PHP 7.4, 8.0 and 8.1 are no longer supported.
- A *memory_limit* of 60 MB is recommended, 32 MB is the minimum. Composer needs more than that when it installs or updates the shop: run it with `COMPOSER_MEMORY_LIMIT=-1` if it runs out of memory.
- The PHP setting *session.auto_start* in the ***php.ini*** file should be disabled (OFF)
- File uploads should be enabled in PHP
- Enabled *allow_url_fopen*
- Apache server variables *REQUEST_URI* or *SCRIPT_URI* must be present
- *ini_set* allowed
- PCRE with Unicode support (`/u` modifier)

PHP extensions. The setup stops without these:

- *DOM* (`php-xml`)
- *JSON*
- *iconv*
- *tokenizer*
- *PDO_MySQL*
- *GD* with GIF, JPEG, PNG and FreeType support

The setup warns about these, install them as well:

- *cURL*
- *mbstring*
- *BC Math*
- *OpenSSL*
- *SOAP*

The console command `php o3 shop:doctor` additionally requires *intl*. Install it.

:::{note}
  Set PHP's error_reporting for production to `error_reporting = E_ALL & ~E_NOTICE & ~E_WARNING & ~E_DEPRECATED`, so that notices and deprecations of third-party modules do not reach your visitors. Keep `display_errors` off.
:::

## Composer

The installation of O3-Shop is carried out with the help of Composer. Composer is a dependency manager for PHP, a tool that takes dependencies of program components of a project into account while installing the files of this project into a defined directory.

Composer is required for the installation and every update of O3-Shop. It is not needed at runtime.

The requirements for Composer can be found at [https://getcomposer.org/doc/00-intro.md#system-requirements](https://getcomposer.org/doc/00-intro.md#system-requirements).

For installation instructions, see the Getting Started section of the Composer pages at [https://getcomposer.org](https://getcomposer.org).

- Composer 2.x. The demo image installs the shop with Composer 2.2, the development setup uses the current Composer 2.

:::{attention}
   The limit of 1.7 (Composer 2.2 only, see [below](#requirements-1-7)) does not apply to 2.0.
:::

## Permissions

The web server needs write access to the writable directories of the shop. They are listed in [New installation](NewInstallation.md#adjusting-file-and-directory-permissions).

(requirements-1-7)=

## Requirements of O3-Shop 1.7

For 1.7, your system must meet these requirements instead:

- Apache versions 2.2 or 2.4 (on Linux), 750 MB free webspace, installed extension *mod_rewrite*. If you have Apache 2.3.9, make sure *AllowOverride* has the value *None*.
- MySQL 5.5, 5.7 or 8.0, or MariaDB (tested with MariaDB 10).
- PHP 7.4, 8.0, 8.1 or 8.2, with a *memory_limit* of 60 MB (at least 32 MB), *allow_url_fopen* and *fsockopen* on port 80 enabled.
- PHP extensions: *GD LIB version 2.x*, *PDO_MySQL*, *BC Math*, *JSON*, *iconv*, *tokenizer*, *mbstring*, *cURL*, *SOAP*, *DOM*.
- *openssl* >= 1.0.1, for the modules belonging to a compilation.
- Composer 2.2. A Composer version newer than 2.2 is not supported for 1.7. Install it with:

  ```
  composer selfupdate --2.2
  ```

:::{note}
  For PHP 8 operation of 1.7, it is strongly recommended to set PHP's error_reporting to `error_reporting = E_ALL & ~E_NOTICE & ~E_WARNING & ~E_DEPRECATED`, otherwise you will get a lot of warnings.
:::
