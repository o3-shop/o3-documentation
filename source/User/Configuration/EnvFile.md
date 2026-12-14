# Configuration with .env

```{note}
Applies to **O3-Shop 2.0** (from `v2.0.0-beta3`). In 1.7 the same settings live in `source/config.inc.php`. See [Update from 1.7 to 2.0](../Installation/UpdateTo2.md) to move them.
```

In O3-Shop 2.0 all shop settings that used to be in `config.inc.php` come from the file **`.env`** in the project root (next to `composer.json`). The files `config.inc.php` and `cust_config.inc.php` are no longer read ([o3-shop/o3-shop#304](https://github.com/o3-shop/o3-shop/issues/304)).

Each setting is one line `NAME="value"`. Names start with `O3SHOP_CONF_`. A setting that is not in the file keeps its default (see the tables below).

## How to change a setting

1. Open `.env` in the project root with an editor.
2. Add or change the line. A line with `#` at the start is a comment.
3. The shop reads `.env` on every request. If a change has no effect, clear the cache:

   ```
   vendor/bin/oe-console oe:cache:clear
   ```

   (from 2.0.0-beta4 also `php o3 cache:clear`).

Rules:

- **Booleans** are `1` or `0`. Do not write `true` or `false`.
- **Lists** are comma-separated: `O3SHOP_CONF_ALLOWEDUPLOADTYPES="jpg,png,pdf"`. An empty list value uses the default.
- **JSON values** (only `O3SHOP_CONF_DBDRIVEROPTIONS`) are a JSON object. An invalid value uses the default.
- Put values with spaces or special characters in double quotes.
- You can reuse another variable: `O3SHOP_CONF_SSLSHOPURL="${O3SHOP_CONF_SHOPURL}"`.
- Make `.env` readable, but not writable, for the web server (`chmod 0444 .env`). The admin and `php o3 shop:doctor` warn when it is writable. The setup wizard needs write access once, to fill in the placeholders.
- Do not commit `.env` to git. It holds the database password.

## A real environment variable overrides .env

If a variable is already set in the environment of the process, the value in `.env` is ignored. So you can leave a secret out of the file and set it where the shop runs:

```
# Docker
docker run -e O3SHOP_CONF_DBPWD='secret' ...

# Apache vHost
SetEnv O3SHOP_CONF_DBPWD "secret"

# command line
O3SHOP_CONF_LOG_LEVEL=debug php o3 shop:doctor
```

This works when the PHP setting `variables_order` contains `S` or `E`. The default of `php.ini-production` (`GPCS`) and of the CLI does. With `variables_order = "GP"` PHP does not pass the environment to the shop and the value in `.env` wins.

## Required settings

The shop needs these. Without them, or while they still hold the setup placeholder (like `<dbHost>`), the shop sends you to the setup.

| Variable | Default | Meaning |
|---|---|---|
| `O3SHOP_CONF_DBHOST` | `<dbHost>` | Database server host name or IP address |
| `O3SHOP_CONF_DBPORT` | `<dbPort>` | Database server TCP port, usually `3306` |
| `O3SHOP_CONF_DBNAME` | `<dbName>` | Database name |
| `O3SHOP_CONF_DBUSER` | `<dbUser>` | Database user |
| `O3SHOP_CONF_DBPWD` | `<dbPwd>` | Database password |
| `O3SHOP_CONF_SHOPURL` | `<sShopURL>` | URL of the shop, e.g. `https://shop.example.com/` |
| `O3SHOP_CONF_SHOPDIR` | `<sShopDir>` | Path of the shop's document root on the server. Public layout: `<project>/public/`. Legacy layout: `<project>/source/` |
| `O3SHOP_CONF_COMPILEDIR` | `<sCompileDir>` | Path for temporary files (compiled templates, cache). Public layout: `<project>/var/tmp/`. Legacy layout: `<project>/source/tmp/`. Must be writable |

## URLs and paths

| Variable | Default | Meaning |
|---|---|---|
| `O3SHOP_CONF_SSLSHOPURL` | (empty) | URL of the shop for HTTPS. The shop treats a request over HTTPS as secure only when this is set. The setup writes the value of `O3SHOP_CONF_SHOPURL` here |
| `O3SHOP_CONF_ADMINSSLURL` | (empty) | URL of the admin for HTTPS, if it differs |
| `O3SHOP_CONF_LOG_DIR` | `log` | Log directory, relative to `O3SHOP_CONF_SHOPDIR`. Legacy layout only. In the public layout the log is `var/log/oxideshop.log` |
| `O3SHOP_CONF_ADMINCUSTOMTHEME` | (empty) | Name of an admin child theme folder (in `Application/views/` and `out/`) whose files override single files of the admin theme |

## Setup

| Variable | Default | Meaning |
|---|---|---|
| `O3SHOP_CONF_DELSETUPDIR` | `1` | Delete the `Setup` directory after a successful web setup. Leave it on |
| `O3SHOP_CONF_ALLOWSELFSIGNEDCERTIFICATES` | `0` | Development only: accept a self-signed certificate in the setup's `mod_rewrite` check. Never enable in production |

## Database (advanced)

| Variable | Default | Meaning |
|---|---|---|
| `O3SHOP_CONF_DBTYPE` | `pdo_mysql` | Doctrine DBAL driver |
| `O3SHOP_CONF_DBCHARSET` | `utf8` | Connection charset |
| `O3SHOP_CONF_DBUNIXSOCKET` | (none) | Path of a unix domain socket, instead of host and port |
| `O3SHOP_CONF_DBDRIVEROPTIONS` | `{}` | PDO driver options as a JSON object |
| `O3SHOP_CONF_SLAVEHOSTS` | (none) | Read replicas, comma-separated, e.g. `db2,db3` |
| `O3SHOP_CONF_CONFIGKEY` | built-in key | Key for config values that are stored encoded in the database. Keep the one your shop already uses. Changing it makes stored values unreadable |

## Shop

| Variable | Default | Meaning |
|---|---|---|
| `O3SHOP_CONF_TIMEZONE` | `Europe/Berlin` | PHP default time zone |
| `O3SHOP_CONF_EDITION` | (empty) | Force the shop edition: `CE`, or empty to detect it |
| `O3SHOP_CONF_ALLOWEDUPLOADTYPES` | `jpg,gif,png,pdf,mp3,avi,mpg,mpeg,doc,xls,ppt` | File types that may be uploaded |
| `O3SHOP_CONF_USECRON` | `0` | `1` tells the shop that article price updates are done by a cron job |
| `O3SHOP_CONF_USERIGHTSROLES` | `3` | Rights and roles: `0` off, `1` only in the admin, `2` only in the shop, `3` both |
| `O3SHOP_CONF_SHOWUPDATEVIEWS` | `1` | Show the "Update Views" button in the admin |
| `O3SHOP_CONF_SKIPVIEWUSAGE` | `0` | `1` does not use the database views. Set it temporarily when the views are broken and you cannot reach the admin, then regenerate the views and set it back |
| `O3SHOP_CONF_BASKETRESERVATIONCLEANPERREQUEST` | `200` | How many expired basket reservations are cleaned per request (only with basket reservations on) |
| `O3SHOP_CONF_USERCOMPONENTNAMES` | (none) | Overrides the list of frontend user components |
| `O3SHOP_CONF_MULTILANGTABLES` | (none) | Additional multi-language tables, comma-separated |
| `O3SHOP_CONF_OFFLINEWARNINGINTERVAL` | `300` | Seconds between two warning e-mails while the shop is offline |
| `O3SHOP_CONF_O3SHOPPHP` | `o3shop.php` | File name of the SEO URL processor. Deprecated, do not change |
| `O3SHOP_CONF_UTFMODE` | `1` | Kept for old modules. Do not change |
| `O3SHOP_CONF_DONOTDISABLEMODULEONERROR` | `0` | Deprecated, will be removed |

## Logging and debugging

| Variable | Default | Meaning |
|---|---|---|
| `O3SHOP_CONF_LOG_LEVEL` | `error` | Log level: `emergency`, `alert`, `critical`, `error`, `warning`, `notice`, `info`, `debug` |
| `O3SHOP_CONF_UNKNOWN_CONTROLLER_LOG_LEVEL` | `error` | Level for requests with an unknown controller (for example bots). `warning` keeps them out of an error-only log. An invalid value falls back to `error`. Set it in `.env`: a real environment variable is only seen when `variables_order` contains `E` |
| `O3SHOP_CONF_ADMINEMAIL` | (empty) | Address that gets the warnings while the shop is offline |
| `O3SHOP_CONF_LOGCHANGESINADMIN` | `0` | Log every change made in the admin |
| `O3SHOP_CONF_SEOLOGGING` | `0` | Log requests that were not redirected to the SEO URL (in a productive shop) |
| `O3SHOP_CONF_DEBUG` | `0` | Debug mode, see below. Do not use in production |
| `O3SHOP_CONF_DEBUGTEMPLATEBLOCKS` | `0` | Highlight template blocks in the storefront, for module developers |
| `O3SHOP_CONF_DEBUGSLOWQUERYTIME` | `20` | Time in ms from which a query counts as slow |

Values of `O3SHOP_CONF_DEBUG`: `-1` logs more messages and throws exceptions on errors, `0` off, `1` and `3` Smarty, `4` Smarty and shop template data, `5` delivery cost calculation, `6` SMTP debug messages, `8` shows the Smarty template names (clear the cache after the change).

## Session and cookies

| Variable | Default | Meaning |
|---|---|---|
| `O3SHOP_CONF_FORCESESSIONSTART` | `0` | Start the session on the first page visit, not only when an action needs it |
| `O3SHOP_CONF_SESSIONUSECOOKIES` | `1` | Keep the session ID in a cookie (no `sid` parameter in the URL) |
| `O3SHOP_CONF_COOKIEDOMAINS` | (none) | Cookie domains, comma-separated. Read as a plain list, not as a list keyed by shop ID like `config.inc.php`; check it before you use it with several shops |
| `O3SHOP_CONF_COOKIEPATHS` | (none) | Cookie paths, comma-separated, same note |
| `O3SHOP_CONF_TRUSTEDIPS` | (empty) | IP addresses without the session and user agent checks, comma-separated |

## Search engine robots

| Variable | Default | Meaning |
|---|---|---|
| `O3SHOP_CONF_ROBOTS` | `googlebot,ultraseek,crawl,spider,fireball,robot,slurp,fast,altavista,teoma,msnbot,bingbot,yandex,gigabot,scrubby` | User agents that count as search engine robots |
| `O3SHOP_CONF_ROBOTSEXCEPT` | (empty) | Robots that still get non-static (not SEO) URLs |

## Alternative image server

Set these only when your pictures are on another server. Each is used only when it is not empty.

| Variable | Meaning |
|---|---|
| `O3SHOP_CONF_ALTIMAGEURL` | URL of the image server |
| `O3SHOP_CONF_SSLALTIMAGEURL` | URL of the image server for HTTPS |
| `O3SHOP_CONF_ALTIMAGEDIR` | Directory of the image server |
| `O3SHOP_CONF_SSLALTIMAGEDIR` | Directory of the image server for HTTPS |

## Any other setting

A setting that has no variable above (for example one that a module reads) is set with its exact name after the prefix. The name starts with a lowercase letter and keeps its case. The listed variables win over these.

```
O3SHOP_CONF_toscaUrl="https://example.com/tosca.js"
O3SHOP_CONF_blMyFeature=1
O3SHOP_CONF_iMyLimit=50
O3SHOP_CONF_aMyHosts="a.example,b.example"
```

The type follows the OXID prefix of the name:

| Prefix | Type | Example |
|---|---|---|
| `bl` | boolean | `blMyFeature=1` |
| `i` | integer | `iMyLimit=50` |
| `a` | list (comma-separated), or JSON when the value starts with `[` or `{` | `aMyHosts="a,b"` |
| anything else | string | `toscaUrl="..."` |

## Other variables

| Variable | Where | Meaning |
|---|---|---|
| `O3SHOP_SKIP_SOURCE_OVERWRITE` | Composer, legacy layout | `1` keeps the old files in `source/` during a non-interactive `composer update`. See [Update](../Installation/Update.md) |
| `O3SHOP_CONF_DBROOT`, `O3SHOP_PORT_HTTP`, `O3SHOP_PORT_HTTPS` | Development stack of shop-ce | Only used by the Docker development setup. The shop does not read them |

## Example

A production `.env` for a shop in the public layout:

```
O3SHOP_CONF_DBHOST="127.0.0.1"
O3SHOP_CONF_DBPORT="3306"
O3SHOP_CONF_DBNAME="o3_shop"
O3SHOP_CONF_DBUSER="o3_shop"
O3SHOP_CONF_DBPWD="secret"

O3SHOP_CONF_SHOPURL="https://shop.example.com/"
O3SHOP_CONF_SSLSHOPURL="${O3SHOP_CONF_SHOPURL}"
O3SHOP_CONF_SHOPDIR="/var/www/my-shop/public/"
O3SHOP_CONF_COMPILEDIR="/var/www/my-shop/var/tmp/"

O3SHOP_CONF_LOG_LEVEL="error"
O3SHOP_CONF_ADMINEMAIL="ops@example.com"
```

The complete list with all defaults is also in the file `.env.example` in the shop-ce repository ([o3-shop/shop-ce](https://github.com/o3-shop/shop-ce/blob/b-2.0/.env.example)).
