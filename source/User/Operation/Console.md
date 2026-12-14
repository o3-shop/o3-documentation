# The php o3 console

`php o3` is the command line tool of O3-Shop. You run it in the project directory, the one that holds `composer.json` and `.env`.

```
php o3 list
php o3 help shop:update
```

:::{note}
Available from 2.0.0-beta4 (o3-shop/shop-ce#364 and #369). Before that, use `vendor/bin/oe-console` with the `oe:*` names.
:::

## How to start it

| Call | When |
|---|---|
| `php o3 <command>` | The project has the file `o3` in its root. |
| `vendor/bin/o3 <command>` | Always. Composer links it. |
| `vendor/bin/oe-console oe:<command>` | The old console. It still works. |

Projects that you convert with `convert-to-public-layout.php` get the file `o3`. See [Update from 1.7 to 2.0](../Installation/UpdateTo2.md).

## Two kinds of commands

**Tooling commands** start no shop. They need only PHP, the Composer autoloader and the file `.env`. They work in a fresh, broken or not yet installed shop.

**Shop commands** boot the shop and its container first. They come from the core and from active modules. `php o3 list` and `php o3 help <command>` still need no database: the shop boots on first use and no command is built just to list it.

| Command | Needs a database? |
|---|---|
| `list`, `help`, `completion` | No |
| `make:module`, `make:theme`, `make:lang` | No |
| `ide-helper` | No |
| `shop:maintenance` | No |
| `shop:doctor` | No. It reports an unreachable database as a failed check. |
| `shop:install` | A database server. It creates the database if it is missing. |
| `shop:update` | Yes. `shop:doctor` stops it otherwise. |
| `module:*`, `theme:*`, `cache:clear`, `migrate:*`, `user:*`, `template:check` | Yes |

If the shop cannot boot (broken `.env`, missing `vendor/`), `php o3 list` shows the tooling commands and one line:

```
⚠ Shop commands unavailable: <reason>. Run "php o3 shop:doctor".
```

A shop command then prints the same line and exits with 1.

A module command whose constructor fails (for example without a database) is listed as `⚠ unavailable: <message>`. Running it prints the message and exits with 1.

## Old names

The `oe:*` names are hidden aliases. Both names run the same command.

| Name | Old name |
|---|---|
| `module:activate` | `oe:module:activate` |
| `module:deactivate` | `oe:module:deactivate` |
| `module:install-configuration` | `oe:module:install-configuration` |
| `module:uninstall-configuration` | `oe:module:uninstall-configuration` |
| `module:apply-configuration` | `oe:module:apply-configuration` |
| `module:rebuild-configuration` | `oe:module:rebuild-configuration` |
| `module:refresh-settings` | `oe:module:refresh-settings` |
| `module:check-compat` | `oe:module:check-compat` |
| `theme:activate` | `oe:theme:activate` |
| `theme:deactivate` | `oe:theme:deactivate` |
| `theme:list` | `oe:theme:list` |
| `cache:clear` | `oe:cache:clear` |
| `migrate:status` | `oe:migrate:status` |
| `migrate:verify` | `oe:migrate:verify` |
| `user:create` | `oe:user:create` |
| `user:change-password` | `oe:user:change-password` |
| `template:check` | `o3:check-templates` |

`oe:module:reset-configurations` has no short name.

Commands that modules add keep their own names.

## Options for every command

| Option | Meaning |
|---|---|
| `-h`, `--help` | Show help for the command. |
| `-q`, `--quiet` | No output. |
| `-V`, `--version` | Show the version. |
| `--ansi`, `--no-ansi` | Force or switch off colors. |
| `-n`, `--no-interaction` | Never ask a question. Use it in scripts. |
| `-v`, `-vv`, `-vvv` | More output. |

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success. |
| `1` | The command failed, or a check found an error. |
| `2` | Wrong use: an unknown state, a missing argument or option. |

A few commands use more codes: `user:create` (1 to 4) and `user:change-password` (1 or 2). They are listed with the command.

:::{attention}
`module:activate` and `module:deactivate` print an error for an unknown module id but still exit with 0. In a script, check the output, or run `php o3 module:check-compat <id>` first.
:::

## Where to go on

- [Shop commands](ConsoleShopCommands.md): modules, themes, cache, migrations, users, templates.
- [Tooling commands](ConsoleToolingCommands.md): `make:*`, `shop:*`, `ide-helper`.
- [Everyday tasks on the command line](CommandLineTasks.md)
