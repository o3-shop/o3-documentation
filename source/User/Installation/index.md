# Installation

This section covers installing O3-Shop, updating it and moving from other versions. Settings after the installation are described in [Configuration](../Configuration/index.md).

```{note}
**O3-Shop 2.0 is in beta** (`v2.0.0-beta6`). The pages describe 2.0. Where 1.7 differs, the page says so and keeps the 1.7 steps in a separate, labelled section.
```

## Ensure

Ensure your system can meet the requirements of O3-Shop 2.0:

- PHP 8.2 or newer
- MySQL 5.5, 5.7, 8.0 or MariaDB 10, 11
- Apache with `mod_rewrite`
- Composer 2

For 1.7 these are PHP 7.4 to 8.2 and Composer 2.2. Details: [System Requirements](SystemRequirements.md).

## Prepare

Install/update missing components, e.g. update Composer.

## Perform

Just want to try O3-Shop? Start the [demo Docker image](DemoImage.md) with one command.

Which page do you need?

| I want to ... | Page |
|---|---|
| install a new shop | [New installation](NewInstallation.md) |
| update 2.0 to a newer 2.0 release, or 1.7 to a newer 1.7 release | [Update](Update.md) |
| move a 1.7 shop to 2.0 | [Update from 1.7 to 2.0](UpdateTo2.md) |
| move an OXID eShop 6.4 to O3-Shop | [Migrate from OXID eShop](Migration.md) |

```{toctree}
:maxdepth: 1
Try the demo (Docker) <DemoImage>
New installation <NewInstallation>
Migrate from OXID eShop <Migration>
Update <Update>
Update from 1.7 to 2.0 <UpdateTo2>
```
