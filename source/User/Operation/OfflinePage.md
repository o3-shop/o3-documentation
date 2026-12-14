# Offline page and 503

When the shop cannot serve a page, visitors see the offline page: a short text in German and English. Since 2.0 the page answers with the right HTTP status, so search engines and monitors know that the outage is temporary (o3-shop/o3-shop#26).

## When the page appears

| Situation | HTTP status |
|---|---|
| [Maintenance mode](MaintenanceMode.md) is on | `503 Service Unavailable`, `Retry-After: 3600` |
| The shop is switched off in the admin (*Active* is not set) | `503 Service Unavailable`, `Retry-After: 3600` |
| The database cannot be reached or a database error stops the request | `503 Service Unavailable`, `Retry-After: 3600` |
| Any other unexpected error | `500 Internal Server Error` |

A `503` with `Retry-After` tells search engines to come back later and keep the page in their index. The old answer, `500`, made them drop pages. The offline page also reloads itself every 10 seconds.

Visitors never see paths or error texts. The details are in the [log](Logging.md).

## The warning email

When the database cannot be reached, the shop sends an email to the address in `O3SHOP_CONF_ADMINEMAIL`. To not flood the mailbox, it sends at most one email per interval. The interval is `O3SHOP_CONF_OFFLINEWARNINGINTERVAL` seconds, default `300`. No email is sent in debug mode (`O3SHOP_CONF_DEBUG=1`).

## Change the page

The page is the file `offline.html`:

| Layout | File |
|---|---|
| Public layout | `public/offline.html` |
| Old `source/` layout | `source/offline.html` |

Edit it. It is plain HTML, so use inline CSS and no files from the shop, because the shop may not work when it is shown. Keep the `<meta name="robots" content="noindex, nofollow">` line.

The file is part of the shop package. Check it after an update.

## Your own code for the page

You can define the function `oxTriggerOfflinePageDisplay()` in the file `modules/functions.php` (`public/modules/functions.php` in the public layout, `source/modules/functions.php` in the old layout). The shop loads this file before it defines its own function, so yours wins. The shop then calls it with the status (`503` or `500`) and your function sends its own headers and body. The default function sends the status and `Retry-After` and prints `offline.html`.

## Check it

```
php o3 shop:maintenance on
curl -sI https://shop.example.com/ | head -3
php o3 shop:maintenance off
```

The first line must be `HTTP/1.1 503 Service Unavailable`.
