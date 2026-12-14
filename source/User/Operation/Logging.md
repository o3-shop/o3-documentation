# Logging

The shop writes one log file, `oxideshop.log`. Errors, warnings and the messages of modules go there.

## Where the file is

| Layout | File |
|---|---|
| Public layout (2.0) | `var/log/oxideshop.log` |
| Old `source/` layout | `source/log/oxideshop.log` (the directory is `O3SHOP_CONF_LOG_DIR`, default `log`, below `O3SHOP_CONF_SHOPDIR`) |

The web server user must be able to write to the directory. [`shop:doctor`](Doctor.md) checks that. The directory is closed to web access by a `.htaccess` file. Keep it closed: the log can contain customer data.

The file is never rotated by the shop. Use `logrotate` or a similar tool with `copytruncate`, so the shop keeps writing to the same file:

```
/var/www/shop/var/log/oxideshop.log {
    weekly
    rotate 8
    compress
    missingok
    copytruncate
}
```

If the log file cannot be written, the request still goes on: a failing logger does not break the page.

## Log level

Set the level in `.env`:

```
O3SHOP_CONF_LOG_LEVEL="warning"
```

Allowed values, from most to least verbose: `debug`, `info`, `notice`, `warning`, `error`, `critical`, `alert`, `emergency`. The shop writes messages of the chosen level and above. If the variable is not set, the level is `error`.

| Level | Use |
|---|---|
| `debug` | Development. Very noisy, and can slow a shop down. |
| `warning` | A good level for a live shop. |
| `error` | Only real failures. |

The file `.env.example` sets `debug`, because it is made for development. Change it on a live shop.

### Requests for unknown controllers

Bots probe a shop with addresses that do not exist. The shop logs each as an unknown controller. The default level of these messages is `error`, which can fill the log. Lower it:

```
O3SHOP_CONF_UNKNOWN_CONTROLLER_LOG_LEVEL="warning"
```

An invalid value falls back to `error` and logs that.

## Read the log

```
tail -f var/log/oxideshop.log
grep -c "\.ERROR:" var/log/oxideshop.log
```

Each line looks like this:

```
[2026-12-14T09:15:02.123456+01:00] OXID Logger.WARNING: Class\Name::method - Invalid token received from: 'checkout'. {"token":"..."} []
```

Time, logger name, level, message, then data as JSON. Stack traces of exceptions follow in the same entry.

## Messages that the shop and modules write

The O3-Shop project writes its log messages by these rules. If you write a module, follow them too, so that log tools and the people who read the log find what they need.

**Where, what, when.** The time comes from the logger. Start each message with `__METHOD__ . ' - '`, then say what the software does.

1. Prefix: `__METHOD__ . ' - '`. The dash separates where from what.
2. Full sentences in English, ending with a period.
3. Put variables in single quotes: `'$variable'`. An empty value then shows as `''`.
4. Name an id by its meaning: `order-ID '$orderId'`, not `ID '$id'`.
5. Use the active voice: `Fetching articles.`, not `Trying to fetch articles.`
6. Say what it means: `Service returned '200'. Token is still valid.`
7. No line breaks in a message. Log tools read line by line.
8. No binary data. Write `(deleted data for logfile)` instead.
9. Put structured data in the second argument (an array), not in the text.

```php
Registry::getLogger()->info(__METHOD__ . " - Fetching user '$userName' from IDP.");
Registry::getLogger()->error(__METHOD__ . " - Connection to API failed: '$error'.");
Registry::getLogger()->warning(__METHOD__ . " - Invalid token received from: '$source'.", ['token' => $token]);
```

## Other logs

| What | Where |
|---|---|
| Fatal PHP errors of the bootstrap | The same `oxideshop.log`, in an older line format (`[uncaught error] ...`). Visitors see only the [offline page](OfflinePage.md). |
| Health check failures | `oxideshop.log`, at most once per minute and check. See [Monitoring](Monitoring.md). |
| Web server and PHP-FPM logs | Where your server puts them. If a page stays white and `oxideshop.log` has no line, look there. |
