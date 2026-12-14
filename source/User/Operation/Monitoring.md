# Monitoring with /health

The shop has a health endpoint for monitoring tools and for container probes (Docker, Kubernetes, load balancers).

```
GET /health
```

`/health.php` works too. The endpoint starts no session, needs no login and loads no templates.

:::{note}
Available since 2.0.0-beta1 (o3-shop/shop-ce#341).
:::

## Answer

```
curl -i https://shop.example.com/health
```

```
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json

{"status":"ok","checks":{"database":"ok","filesystem":"ok","shop":"ok"}}
```

| Field | Values |
|---|---|
| `status` | `ok`, `degraded` or `fail` |
| `checks` | One entry per check, with the value `ok` or `fail`. The shop check can also say `offline`. |

| HTTP code | `status` | Meaning |
|---|---|---|
| `200` | `ok` | All checks passed. |
| `200` | `degraded` | Only a non-critical check failed. The shop works. |
| `503` | `fail` | A critical check failed. |

The answer holds statuses only, never details. The details of a failed check go to the [log](Logging.md), at most once per minute and check.

## Checks

| Check | Critical | What it does |
|---|---|---|
| `database` | yes | Runs `SELECT 1`. |
| `filesystem` | yes | The compile directory exists and is writable. |
| `shop` | no | Reads the *Active* flag of the shop. A shop that is switched off reports `"shop":"offline"` and the status stays `ok`, because the application itself is healthy. |
| `mail` | no | Only if an SMTP server is set in the shop: checks that it accepts a connection (2 seconds timeout). The result is cached for 60 seconds. Without an SMTP server, the entry is left out. |

An unreachable database answers `503` within about 2 seconds, not after a long timeout.

If the health code itself fails (for example the compile directory cannot be created), the answer is `503` with `{"status":"fail","checks":{}}`. The same answer comes if `.env` is not readable.

## Maintenance mode

While [maintenance mode](MaintenanceMode.md) is on, `/health` answers `503` with the offline page as body, not JSON. A probe counts this as down. That is right for a load balancer, but pause alerts during an update.

## Examples

Docker Compose:

```yaml
healthcheck:
  test: ["CMD", "curl", "-fsS", "http://localhost/health"]
  interval: 30s
  timeout: 5s
  retries: 3
```

`curl -f` fails on `503`. For a monitor that reads the body, check `"status":"ok"`.

## Checks from modules

A module adds its own check with a service that implements `HealthCheckInterface` and carries the tag `oxid.health.check`. A check that cannot be loaded is left out, logged, and sets the status to `degraded`. A check that reuses the name of another check is left out and logged. Core checks come first, so a module cannot replace one.
