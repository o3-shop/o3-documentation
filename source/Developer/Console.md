# The o3 console

`php o3` is the command line interface of O3-Shop 2.0. It lists and runs its commands
without a database connection and without a running shop, so it also works on a shop that
is not installed yet or whose configuration is broken.

:::{note}
Available from 2.0.0-beta4 (o3-shop/shop-ce#364). `shop:install`, `shop:maintenance` and
`ide-helper` come with o3-shop/shop-ce#369.

In 2.0.0-beta3 the console is `vendor/bin/oe-console` and the commands have the `oe:`
prefix: `vendor/bin/oe-console oe:module:activate <id>`. In later versions both work:
`oe-console` and the `oe:*` names stay as aliases.
:::

The commands for operating a shop (update, maintenance, cache, users) are also described in the
[operations manual](../User/Operation/Console.md). This page is the developer view:
the generators, the architecture and how to add commands.

## Starting the console

```bash
php o3 list                      # in the project root
vendor/bin/o3 list               # works from any directory of the project
```

`o3` is copied into the project root by the shop-composer-plugin. `bin/oe-console` runs the
same application.

The shop is only booted (`bootstrap.php`, the DI container) when a command that needs it
runs. `list`, `help` and the `make:*`, `shop:*` and `ide-helper` commands do not boot it.
If the shop cannot boot (broken `.env`, missing `vendor/`), `list` still shows those commands
and adds one line: `Shop commands unavailable: <message>. Run "php o3 shop:doctor".`

Option `--shop-id=<id>` selects the shop in a multi-shop installation.

## Commands

### Setup and maintenance

| Command | What it does |
|---|---|
| `shop:doctor` | Checks PHP version and extensions, `.env`, the database connection, writable directories and the layout. Exit code 1 if a check fails |
| `shop:install --admin-email=<mail> [--admin-password=<pw>] [--demodata] [--lang=de] [--country=DE]` | Installs the shop into the database from `.env`, in the order of the web wizard: database schema, initial data and migrations (or migrations, demo data and its pictures with `--demodata`), shop settings, admin user, views, theme activation, cache. It creates the database if it is missing and refuses a database that already holds a shop |
| `shop:update [--dry-run] [--no-composer]` | Runs `shop:doctor`, switches maintenance mode on, runs `composer update`, the migrations, the views generator and `cache:clear`, and switches maintenance mode off again. Stops at the first failing step and then leaves maintenance mode on. `--dry-run` only runs the doctor and prints the steps |
| `shop:maintenance on\|off\|status` | Creates or removes the flag file `var/maintenance`. While it exists, the storefront answers `503` with `Retry-After`, the admin keeps working |
| `ide-helper` | Generates the IDE helper files |
| `cache:clear` | Empties the compile directory (`sCompileDir`): the compiled container, templates and the language and module caches |

### Modules and themes

| Command | What it does |
|---|---|
| `module:activate <module-id>` / `module:deactivate <module-id>` | Activates or deactivates a module |
| `module:install-configuration <module-source-path> [<module-target-path>]` / `module:uninstall-configuration <module-source-path>` | Stores the configuration of a module (from its `metadata.php`) in the project configuration, or removes it |
| `module:apply-configuration` | Applies the stored configuration of all modules |
| `module:rebuild-configuration` | Rebuilds the project configuration from the modules on disk; entries of modules whose `metadata.php` is gone are removed |
| `module:refresh-settings [<module-id>] [--shop-id=<id>] [--from-metadata]` | Re-applies the stored configuration to the shop without changing the activation state. Without a module id every configured module is refreshed. With `--from-metadata` it first reads the module's `metadata.php` again, for a module whose `metadata.php` changed on disk. Settings that were changed in the admin are kept |
| `module:check-compat [<module-id>] [--format=json] [--strict]` | Checks installed modules for code that breaks in this shop version, see [Module compatibility](../Extensions/ModuleCompatibility.md) |
| `theme:list`, `theme:activate [<theme-id>]`, `theme:deactivate <theme-id>` | Lists, activates and deactivates themes. Without an id, `theme:activate` re-applies the settings of the current theme |

### Generators

| Command | What it does |
|---|---|
| `make:module <vendor>/<name>` | A module package, see [Writing a module](../Extensions/WritingModules.md) |
| `make:theme <vendor>/<name>` | A child theme package, see [Child theme](../Extensions/Childtheme.md) |
| `make:lang <code>` | A language pack module, see [Language packs](../Extensions/LanguagePacks.md) |

### Database and users

| Command | What it does |
|---|---|
| `migrate:status`, `migrate:verify` | Show the state of the shop's database migrations; `migrate:verify` exits non-zero if the migration did not finish cleanly |
| `user:create`, `user:change-password` | Creates a user (admin or customer), changes or resets a password |
| `template:check` | Checks that the assets of the revocation feature (templates, translations) exist for the active theme and languages |

The old names (`oe:module:activate`, `oe:cache:clear`, `o3:check-templates`, ...) are hidden
aliases of the same commands.

## The generators

`make:module`, `make:theme` and `make:lang` write a Composer package to
`packages/<vendor>/<name>/`, add the path repository `{"type": "path", "url": "packages/*/*"}`
to the root `composer.json` if it is missing, and run `composer require <vendor>/<name>:@dev`.
Then they print the next step. They share these rules:

- They refuse to write into an existing directory.
- The package name must be a valid Composer name (lowercase, `vendor/name`).
- `--no-require` writes the package and the repository entry, but does not run Composer. Run
  `composer require <vendor>/<name>:@dev` yourself afterwards.
- In the legacy layout they work too, but warn: Composer copies the package into `source/`,
  so a change in `packages/` needs `composer update <vendor>/<name>`. In the public layout
  the package is linked and changes apply at once.

(console-writing-your-own-command)=

## Writing your own command

Commands are Symfony Console commands (Symfony Console 5.4), registered as services with the
`console.command` tag. A module ships them in its `services.yaml`.

```php
<?php

namespace Acme\Hello\Command;

use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputArgument;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;

class HelloCommand extends Command
{
    protected function configure(): void
    {
        $this
            ->setDescription('Prints a greeting.')
            ->addArgument('name', InputArgument::OPTIONAL, 'Who to greet', 'world');
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $output->writeln('Hello ' . $input->getArgument('name') . '!');

        return Command::SUCCESS;
    }
}
```

```yaml
services:
  _defaults:
    autowire: true
    public: false

  Acme\Hello\Command\HelloCommand:
    tags:
      - { name: 'console.command', command: 'acme:hello', description: 'Prints a greeting.' }
```

```bash
php o3 acme:hello Nick
```

Two details matter:

- **`description` in the tag.** With a `description` attribute (use the same text as in
  `setDescription()`), the command is loaded lazily: `list` and `help` read name and
  description from the tag and never construct the command. Without it, `list` constructs
  every command. If the constructor throws, for example because it opens a database
  connection and there is none, `list` shows the command as `unavailable: <message>`
  instead of failing.
- **Name in the tag.** Put the name in the `command` attribute. The old way, `setName()` in
  `configure()` with a bare `{ name: 'console.command' }` tag, still works, but such a
  command is always constructed.

An alias is added with a pipe: `command: 'acme:hello|acme:greet'`. A command that should
only be available where its module is active extends
`OxidEsales\EshopCommunity\Internal\Framework\Console\AbstractShopAwareCommand`; in a shop
where the module is inactive it is reported as not found.

Constructor arguments are autowired. A command that reads or writes the database can use
the services of the shop (for example `QueryBuilderFactoryInterface`) like any other
service; see [Module services](../Extensions/ModuleServices.md).

## How `list` stays fast

For contributors: `Internal/Framework/Console/` holds the application
(`O3Application`), the lazy loader (`ShopCommandLoader`) and `Tooling/` with the commands that
must not boot the shop (`make:*`, `shop:*`, `ide-helper`). Those commands get a
`ProjectPaths` object (project root, shop source, themes, layout, `.env`) and must not use
`Registry`, `oxNew`, the container or the database. The one exception is the database check of
`shop:doctor`, which opens a single PDO connection with the credentials from `.env`.

A core command is a normal service with a `console.command` tag in a `services.yaml` of
`Internal/Framework/`, with the new name, the old `oe:` name as alias and the
`description`:

```yaml
- { name: 'console.command', command: 'module:activate|oe:module:activate', description: 'Activates a module.' }
```
