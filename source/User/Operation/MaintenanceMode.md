# Maintenance mode

Maintenance mode closes the storefront for visitors. It is meant for updates and other work on the shop.

:::{note}
Available from 2.0.0-beta4 (o3-shop/shop-ce#369).
:::

## Switch it on and off

```
php o3 shop:maintenance on
php o3 shop:maintenance off
php o3 shop:maintenance status
```

`status` is the default. The command prints one line:

```
Maintenance mode is on: the storefront answers 503, the admin works.
Maintenance mode is off.
```

Exit codes: `0` success, `1` the flag file cannot be written or removed, `2` unknown state.

## What it does

Maintenance mode is a flag file: `var/maintenance` in the project directory. While the file exists:

- Every storefront request answers `503 Service Unavailable` with the header `Retry-After: 3600`. The body is the [offline page](OfflinePage.md).
- The check runs first in `bootstrap.php`, before any shop code loads. It works even while `vendor/` is half updated or the database is down.
- The admin (`/admin/`) keeps working. Log in as usual.
- The command line keeps working.
- [`/health`](Monitoring.md) answers `503` too. A monitor sees the shop as down. The body is the offline page, not JSON.

You can create or delete the file by hand. Its content is only the time it was switched on.

```
touch var/maintenance
rm var/maintenance
```

The path is `var/maintenance` below the project directory in the public layout and in the old `source/` layout. `php o3 shop:maintenance on` creates `var/` if it is missing.

## Change the page that visitors see

See [Offline page and 503](OfflinePage.md).

## Maintenance mode and shop:update

[`shop:update`](UpdateShop.md) switches maintenance mode on by itself and off at the end. If a step fails, it stays on.

## Not the same as "shop inactive"

In the admin, the checkbox *Active* under Master Settings, Core Settings, Main switches the shop off as well: visitors get the same offline page with `503`. That setting is stored in the database, and the admin needs the database for it. The flag file does not.
