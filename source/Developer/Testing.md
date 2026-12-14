# Testing

Every code change comes with tests, and the full suite must be green before a pull request
is merged. This page describes the test suites of the shop, how to run them, and how to test
a module.

Run the commands in the [development environment](DevelopmentEnvironment.md). Start the
containers first with `./docker.sh start`.

## Test suites

| Suite | Directory | Needs | Runs |
|---|---|---|---|
| Unit | `tests/Unit/` | Shop container with test database | `./docker.sh test` |
| Integration | `tests/Integration/` | A fully installed shop with demo data; a few tests make real HTTP requests | `./docker.sh test --fast tests/Integration/...` |
| Acceptance (browser) | `tests/Acceptance/playwright/` | The running shop at `http://localhost:8080` | `./docker.sh playwright` |
| Migration end-to-end | `tests/Migration/e2e/` | Docker; builds an OXID 6.4.3 database and migrates it | `tests/Migration/e2e/run-migration-e2e.sh` |
| Quarantine | tests in the PHPUnit group `quarantine` | Slow or special tests that are not part of the normal run | `./docker.sh quarantine` |

The unit tests mirror `source/`: the test of
`source/Core/Config.php` is `tests/Unit/Core/ConfigTest.php`, namespace
`OxidEsales\EshopCommunity\Tests\Unit\Core`. Test classes are named `<ClassName>Test`.

### Unit and integration tests

The shop uses PHPUnit 9 with the bootstrap of the testing library
(`vendor/o3-shop/testing-library/bootstrap.php`).

```bash
./docker.sh test                                      # all unit tests
./docker.sh test --fast tests/Unit/Core/ConfigTest.php  # one file, no shop reinstall
./docker.sh test --fast tests/Integration/Internal      # integration tests of a directory
./docker.sh test --all-failures                       # do not stop at the first failure
./docker.sh test --coverage tests/Unit                # with coverage reports
```

- Without `--fast` the run goes through the `runtests` wrapper of the testing library, which
  rebuilds the test database first. With `--fast` PHPUnit runs directly and expects a ready
  database. Use `--fast` while you work on a test, and the full run before you push.
- The runner switches the database to `o3shop-test` (`O3SHOP_CONF_DBNAME` in `.env`). The
  development database is not touched.
- `tests/phpunit.xml` stops at the first error or failure (`stopOnError`, `stopOnFailure`).
  `--all-failures` switches that off for one run, which helps when one change breaks many
  tests (renamed fixtures, new seed data).
- `./docker.sh test` clears the application cache before it starts. A stale compiled
  container is a common cause of confusing failures; if you changed the constructor of a
  service and the container cache is stale, `cache:clear` itself can fail. Delete the files
  in the compile directory (`source/tmp/`) by hand in that case.
- Unit tests of container services use Prophecy (`$this->prophesize(...)`). The legacy tests
  in `tests/Unit/Core` and `tests/Unit/Application` use PHPUnit mocks; match the style of the
  file you edit.
- Integration tests of container services use the `ContainerTrait`
  (`tests/Integration/Internal/ContainerTrait.php`), which builds a test container.
- Coverage reports are written to `coverage/` (`coverage.xml` in Clover format, `html/`,
  `junit.xml`).

### Backward compatibility test

`tests/Unit/BackwardsCompatibility/BackwardsCompatibilityTest.php` guards the API that
modules for OXID 6.4 and O3-Shop 1.x use. It compares the classes of the unified namespace
with a snapshot of the 6.x API and fails when a public or protected method disappears, gets
`final`, or gets a native parameter or return type. If your change fails this test, change the change: modules written for 1.x have to
keep working.

### Browser tests (Playwright)

The browser tests are written in TypeScript and replaced the Codeception/Selenium suites,
which were removed in 2.0.

```bash
./docker.sh playwright                          # all specs
./docker.sh playwright tests/admin/revocation/  # one folder
./docker.sh playwright -g "submits successfully"
```

The first run installs the dependencies and Chromium. Selectors live in page objects
(`pages/`), never in the specs. Tests create their own data through the `db` fixture and
delete it again. The mail catcher is reset between tests. When a form is rejected, a test
asserts that the submitted values are still in the form.

### Migration end-to-end

`tests/Migration/e2e/` loads an OXID 6.4.3 database with demo data, installs O3-Shop on it,
runs the migrations and the views generator, runs `migrate:verify` and checks that the shop
and the admin respond. CI runs it for MariaDB 10.11 and 11.8 and MySQL 8.0, each with PHP
8.2 to 8.5. Run one cell locally with `DB_IMAGE` and `PHP_VERSION`:

```bash
DB_IMAGE=mysql:8.0 PHP_VERSION=8.3 tests/Migration/e2e/run-migration-e2e.sh
```

## Static analysis and code style

| Tool | Command | Notes |
|---|---|---|
| php-cs-fixer | `./docker.sh cs-fixer` | Rules in `.php-cs-fixer.dist.php`; rewrites the files |
| PHPStan | `./docker.sh phpstan` | Level 5. `phpstan-baseline.neon` holds the old findings, so only new code is judged |
| Rector | `./docker.sh rector` | Dry run. The rules only change method bodies: signatures stay as they are because of modules |
| `composer audit` | part of `./docker.sh test-all` | Fails on advisories of installed packages |

## Coverage threshold

Coverage of the unit tests must be at least **90 %**. `./docker.sh test-all-coverage` runs
cs-fixer and the suite with a coverage report and then calls
`bin/check-coverage-threshold.php`, which reads `coverage/coverage.xml` and fails below the
threshold (`COVERAGE_THRESHOLD` overrides the value for experiments). CI enforces the same
limit.

A very low local value usually means the run stopped at the first failure (see
`stopOnFailure` above), not that coverage is missing. Run `--all-failures` and look at the
failing test.

## What CI runs

The workflow *Code Quality* runs on every pull request:

| Job | Content |
|---|---|
| cs-fixer | php-cs-fixer in check mode |
| phpstan | `composer audit`, Rector dry run, PHPStan |
| test | Unit tests with coverage on PHP 8.2, 8.3, 8.4 and 8.5; the 90 % check |
| integration | `tests/Integration` in three shards, PHP 8.2 |
| e2e | The Playwright suite against a natively installed shop |

*migration-e2e* runs when migration or tooling files change. *CodeQL* scans the code.

## Testing a module

Module tests use the same library. Add it as a development dependency to your project (the
`o3-shop/o3-shop` project template has it):

```json
"require-dev": {
    "o3-shop/testing-library": "^v2.0.2"
}
```

The configuration file `test_config.yml` in the project root is generated on
`composer install` from the library's `test_config.yml.dist`. These keys matter for a module:

```yaml
mandatory_parameters:
    shop_path: source                       # the shop's source directory
    shop_tests_path: tests
    partial_module_paths: acme/hello        # the module to test: path below the modules directory
optional_parameters:
    run_tests_for_shop: false               # only the module's tests
    run_tests_for_modules: true
    activate_all_modules: false             # only the tested module is activated
```

`partial_module_paths` takes the target directory of the module (`acme/hello`), several
modules are separated by commas. The module's tests are in its `tests/` directory, split into
`Unit/` and `Integration/`. Run them with:

```bash
vendor/bin/runtests
XDEBUG_MODE=coverage vendor/bin/runtests-coverage
```

`runtests` accepts PHPUnit arguments (`--filter`, a file path). The PayPal module
(`o3-shop/paypal-module`) is a complete example, including `composer` scripts for PHPStan and
PHPMD.
