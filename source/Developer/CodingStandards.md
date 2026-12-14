# Coding standards

These are the rules for code in `o3-shop/shop-ce` and the other O3-Shop repositories. They
are also a good baseline for modules. Tools check most of them: `./docker.sh cs-fixer` and
`./docker.sh phpstan` (see [Testing](Testing.md)).

## PHP

- O3-Shop 2.0 requires **PHP 8.2 or newer** and is tested on 8.2 to 8.5. Code for the 1.x line
  has to run on PHP 7.4; do not use PHP 8 syntax in changes that go to `b-1.7`.
- Style is **PSR-12**, enforced by PHP-CS-Fixer with `.php-cs-fixer.dist.php`: short array
  syntax, single quotes, ordered imports, no unused imports. Run `./docker.sh cs-fixer` before
  every commit.
- **New files are strictly typed.** They start with `declare(strict_types=1);` and have
  parameter, return and property types.
- Do not add `declare(strict_types=1)` to an existing file that does not have it. That
  changes the semantics of every method in it.
- **Keep existing signatures.** Public and protected methods that existed in 1.7.3 keep their
  signature, with no native types added. Modules written for O3-Shop 1.x and OXID 6.4 override
  them, and PHP rejects an override whose signature does not match the parent.
  `BackwardsCompatibilityTest` checks this. When you add a method to a legacy class, give it
  types, but an override has to match its parent.
- Methods named `_something` are deprecated: the underscore prefix violates PSR-12 and is
  removed in a later major version. New methods have no prefix.
- Create shop objects with `oxNew()` and read shared helpers with `Registry`, not with `new`,
  so that module extensions apply. See [Architecture overview](Architecture.md).
- New business logic goes into services in `source/Internal/` (see the bridge pattern),
  not into new legacy classes.

## Database

- Use the Doctrine DBAL `QueryBuilder`, obtained from `QueryBuilderFactoryInterface`. Never
  use raw PDO or SQL built by string concatenation. The shop uses Doctrine DBAL 2.13.
- Schema and data changes are database migrations (`source/migration/data/Version<timestamp>.php`).
  A migration on a table with `enum` columns (for example `oxarticles`) registers the type
  mapping in its constructor, otherwise Doctrine stops with "Unknown database type enum
  requested":

  ```php
  $this->platform->registerDoctrineTypeMapping('enum', 'string');
  ```

- MariaDB 10.11 and 11.8 and MySQL 8.0 are supported. Do not use `ENCODE()`/`DECODE()`; MySQL 8
  removed them.

## Translations

Every text that a user sees goes through the translation engine: button labels, validation
messages, headings, e-mail subjects and bodies, admin labels. Do not write a sentence into a
template or a controller.

- Smarty: `[{oxmultilang ident="IDENT"}]`. Twig: the `translate` function.
- PHP: `Registry::getLang()->translateString('IDENT', $languageId, $isAdmin)`.
- Add the ident to the `de` and `en` language files. A German wording from an issue is the
  default value of the `de` file, not a literal in the code.
- A form that is rejected on the server renders again with the values the user entered.
- A missing template, translation or asset must not break a page: fall back and write a log
  entry.

## Templates

- The shop supports Smarty 2.6 and Twig 3. Storefront templates are Smarty (`.tpl`) or Twig
  (`.html.twig`) depending on the theme; the admin is Smarty.
- Escape in Twig by default; mark HTML explicitly with `|raw`. See
  [Themes](../Extensions/Themes.md).
- In the PHP code of a view, do not echo HTML. Pass data to the template.

## Logging

Log with the PSR-3 logger, `Registry::getLogger()` or an injected `Psr\Log\LoggerInterface`
(Monolog 2). Messages follow the "three W's": when, where, what.

- **When:** Monolog writes the time with microseconds and time zone (ISO 8601). Do not add it.
- **Where:** start with `__METHOD__ . ' - '`. The dash separates the place from the message.
- **What:** say what the software is doing, in complete English sentences that end with a
  period.

Rules:

1. Prefix with `__METHOD__ . ' - '`.
2. Complete sentences ending with `.`.
3. Put variables in single quotes: `'$variable'`, so that an empty value shows as `''`.
4. Name IDs by what they identify: `order-ID '$orderId'`, not `ID '$id'`.
5. Use the active voice: `Fetching articles.`, not `Trying to fetch articles.`.
6. Say what it means: `Service returned '200'. Token is still valid.`
7. English only.
8. No line breaks; log tools read line by line.
9. No binary data. Replace it with `(deleted data for logfile)`.
10. Put structured context in the second argument, an array.

```php
// Correct
Registry::getLogger()->info(__METHOD__ . " - Fetching user '$userName' from IDP.");
Registry::getLogger()->error(__METHOD__ . " - Connection to API failed: '$error'.");
Registry::getLogger()->warning(__METHOD__ . " - Invalid token received from: '$source'.", ['token' => $token]);

// Wrong: no dash, no quotes, no period, "trying to", unlabeled ID
Registry::getLogger()->info(__METHOD__ . 'Trying to fetch user ' . $userName);
Registry::getLogger()->debug(__METHOD__ . " - Found order with ID '$id'.");
```

Levels follow RFC 5424: `DEBUG`, `INFO`, `NOTICE`, `WARNING`, `ERROR`, `CRITICAL`, `ALERT`,
`EMERGENCY`. The log file is `oxideshop.log` in the log directory (`var/log/` in the public
layout, `source/log/` in the legacy layout).

(codingstandards-git)=

## Git

- **Branches:** a feature branch is named `<issue number>-short-description`, for example
  `275-category-visibility-warning`. Branch off the line you target: `b-2.0` for 2.0, `b-1.7`
  for fixes of the 1.7 line.
- **Commits:** the message starts with a type: `feat:`, `fix:`, `docs:`, `refactor:`,
  `test:`, `build:`, optionally with a scope (`fix(console): ...`). Keep commits focused.
- **Issues** live in the central repository `o3-shop/o3-shop`, not in the repository of the
  code. In a pull request or commit write the cross-repository form, for example
  `Closes o3-shop/o3-shop#221`. A plain `#221` points into the repository of the pull request
  and is wrong.
- **Pull requests** target the line branch, name the issue, summarize the change and say how
  it was tested. See [How to contribute](HowToContribute.md).

## Wording

This project is O3-Shop. In new text, write "O3" or "O3-Shop" when you describe the project and
its conventions. Write "OXID" only for a literal class, namespace or path (`OxidEsales\...`),
the `OX` column prefix, or the history of the upstream project.
