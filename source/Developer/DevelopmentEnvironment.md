# Development environment

The shop repository `o3-shop/shop-ce` ships a complete Docker setup. `./docker.sh` is the
only script you need: it starts the shop, a database and a mail catcher, and runs the tests
and code checks inside the container. PHP, Composer, PHPUnit and php-cs-fixer run in the
container, not on your host.

You need Docker with Compose (Docker Desktop, Colima or an engine on Linux) and Git.

## Start the shop

```bash
git clone https://github.com/o3-shop/shop-ce.git
cd shop-ce
git switch b-2.0            # the 2.0 line; the default branch is still b-1.7
./docker.sh start
```

The first start takes one to two minutes: it installs the Composer dependencies, imports the
database with the demo data, clones the storefront themes and the satellite repositories
(`testing-library`, `shop-demodata-ce`, `tinymce-editor`) and activates the theme. The
command returns when the shop answers.

| What | URL |
|---|---|
| Shop | http://localhost:8080 (also https://localhost:8443, self-signed) |
| Admin | http://localhost:8080/admin/, login `admin@example.com`, password `admin123` |
| Adminer (database) | http://localhost:8081 |
| Mailpit (all outgoing mail) | http://localhost:8025 |

The setup creates `.env` from `.env.example` on the first start. The development stack uses
the legacy layout: the shop is served from `source/`.

Always run `./docker.sh start` before any other command. The other commands assume the
containers are up.

## Commands

| Command | What it does |
|---|---|
| `./docker.sh start` | Starts the containers and waits until the shop is ready |
| `./docker.sh stop` | Stops the containers |
| `./docker.sh rebuild` | Rebuilds the containers from scratch. Slow; only when the image or the setup is broken |
| `./docker.sh test [options] [path...]` | Runs PHPUnit, see [Testing](Testing.md). Default: `tests/Unit` |
| `./docker.sh test --fast <path>` | Runs one test file or directory directly, without reinstalling the shop |
| `./docker.sh test-all` | `composer audit`, `npm audit` of the o3-theme, php-cs-fixer, then the unit tests |
| `./docker.sh test-all-coverage` | The same with a coverage report, and a check that coverage is at least 90 % |
| `./docker.sh quarantine` | Runs only the tests in the `quarantine` group (slow or special tests) |
| `./docker.sh cs-fixer` | Runs php-cs-fixer on the code base (rewrites files) |
| `./docker.sh phpstan [--generate-baseline]` | Runs PHPStan. Generate the baseline only after you fixed errors, never to hide new ones |
| `./docker.sh rector` | Shows the refactorings Rector proposes (dry run) |
| `./docker.sh xdebug on\|off\|status` | Switches step debugging |
| `./docker.sh playwright [args]` | Runs the Playwright browser tests |

Run `./docker.sh` without arguments for the short help.

### Console commands in the container

`docker.sh` has no console wrapper. Run `php o3` (or `php bin/oe-console` on a version
without the o3 console) in the shop container:

```bash
cd docker
docker compose exec shop php o3 cache:clear
docker compose exec shop php o3 module:activate acme_hello
```

The compose project is called `o3shop-<name of the checkout directory>`, so the shop
container of a checkout in `shop-ce` is `o3shop-shop-ce-shop-1`.

### Several checkouts at the same time

In a Git worktree (a path with `.claude/worktrees/` in it) `docker.sh` computes its own
ports and database name from the directory name, so worktrees and the main checkout do not
collide. The database server is shared; each worktree gets its own database
(`o3shop_<port>`). The ports are printed by `./docker.sh start`.

### Step debugging

```bash
./docker.sh xdebug on
```

Xdebug runs in trigger mode: a request only starts a session when it carries
`XDEBUG_TRIGGER` (browser extension *Xdebug Helper* or `?XDEBUG_TRIGGER=1`). For the command
line prefix the command with `XDEBUG_TRIGGER=1`. The IDE listens on port 9003; map your local
`source/` directory to `/var/www/html/source`. Details are in `docs/development/xdebug-step-debugging.md`
in the repository.

### Overrides without touching tracked files

Copy `source/bootstrap.custom.php.dist` to `source/bootstrap.custom.php` (gitignored). The
shop loads it at the end of `bootstrap.php`, when the autoloaders, the configuration and
`oxNew()` are available. Use it for debug helpers or `ini_set()` calls. In a project with
the public layout the file lives in `config/bootstrap.custom.php`.

## Working on a theme or a satellite package

The first start clones these repositories into the served paths, so the directories are
real Git working trees:

| Directory | Repository |
|---|---|
| `source/Application/views/o3-theme/` | `o3-shop/o3-Theme`, branch `b-2.0` (Twig) |
| `source/Application/views/wave/` | `o3-shop/wave-theme` |
| `testing-library/` | `o3-shop/testing-library`, branch `b-2.0` |
| `shop-demodata-ce/` | `o3-shop/shop-demodata-ce` |
| `tinymce-editor/` | `o3-shop/tinymce-editor` |

They are gitignored in shop-ce. Commit and push inside them; the clone uses HTTPS, so switch
the remote to SSH once (`git remote set-url origin git@github.com:o3-shop/o3-Theme.git`) to
push. `source/out/<theme>` is a symlink into the theme's `out/` directory, so asset changes
show up at once.

An existing `o3-theme` checkout is kept as it is. To move it to the Twig theme:
`git -C source/Application/views/o3-theme switch b-2.0`.

`./docker.sh cs-fixer` skips these nested clones because they are listed in `.gitignore`. A
new nested clone must be added to `.gitignore`, otherwise php-cs-fixer rewrites its files.

## Working on a module in the shop checkout

Own modules are Composer packages. The generator `php o3 make:module` creates one in
`packages/` and adds a path repository to the root `composer.json`, see
[Writing a module](../Extensions/WritingModules.md). In the development stack (legacy
layout) Composer copies the package into `source/modules/`, so run `composer update
<vendor>/<name>` after every change. In the shop-ce checkout `composer.json` is a tracked
file: do not commit the path repository the generator added.

## Database versions

The stack runs MariaDB 10.11 (the oldest supported version). Other supported versions:
MariaDB 11.8 and MySQL 8.0. To try another one set `O3SHOP_DB_IMAGE` (for example
`O3SHOP_DB_IMAGE=mariadb:11.8 ./docker.sh start`); the choice is remembered in `docker/.env`.
Switching the version needs a new data volume: `cd docker && docker compose --profile db
down -v`. The PHP version of the container is `O3SHOP_PHP_VERSION` (default 8.2).
