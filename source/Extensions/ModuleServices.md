# Module services, events and commands

A module adds its own services to the shop's Symfony DI container with a `services.yaml` in
its root. The same file registers event subscribers, console commands and health checks. Read
{ref}`the architecture overview <architecture-the-di-container-and-servicesyaml>`
first if the container is new to you.

## services.yaml

```yaml
services:
  _defaults:
    autowire: true
    public: false

  Acme\Hello\Service\:
    resource: 'src/Service/*'
```

- The shop imports the file when the module is **activated** and removes the import when the
  module is deactivated. Paths in it (`resource:`) are relative to the file.
- With `autowire: true` the container injects constructor arguments by their type. Every
  class under `src/Service/` becomes a service with its class name as id.
- The services that a module defines are public in the shop's container, so legacy code can
  fetch them. Mark such services `public: true` anyway; the file then also works with a
  container that follows Symfony's default.
- Activation compiles a test container with your file and instantiates the services. A
  class that does not exist, an argument the container cannot resolve or an error in the
  file stops the activation with a message.

A service:

```php
<?php

namespace Acme\Hello\Service;

use OxidEsales\EshopCommunity\Internal\Framework\Module\Configuration\Bridge\ModuleSettingBridgeInterface;

class Greeter
{
    public function __construct(private ModuleSettingBridgeInterface $settings)
    {
    }

    public function greet(string $name): string
    {
        return $this->settings->get('acmeHelloGreeting', 'acme_hello') . ' ' . $name . '!';
    }
}
```

### Use a service in legacy code

Classes that extend `Core\Base` (models, controllers, components) have `getContainer()`:

```php
class Article extends Article_parent
{
    public function getGreeting()
    {
        return $this->getContainer()->get(\Acme\Hello\Service\Greeter::class)->greet($this->oxarticles__oxtitle->value);
    }
}
```

Elsewhere:

```php
use OxidEsales\EshopCommunity\Internal\Container\ContainerFactory;

$greeter = ContainerFactory::getInstance()->getContainer()->get(\Acme\Hello\Service\Greeter::class);
```

### Services of the shop

Autowiring works for the interfaces of the `Internal` namespace, for example:

| Interface | Gives you |
|---|---|
| `Psr\Log\LoggerInterface` | The shop logger (Monolog), writes to `oxideshop.log` |
| `OxidEsales\EshopCommunity\Internal\Framework\Database\QueryBuilderFactoryInterface` | Doctrine DBAL query builder: `$factory->create()` |
| `OxidEsales\EshopCommunity\Internal\Transition\Utility\ContextInterface` | Shop id, paths, log level |
| `OxidEsales\EshopCommunity\Internal\Framework\Module\Configuration\Bridge\ModuleSettingBridgeInterface` | Read and write module settings |
| `Symfony\Component\EventDispatcher\EventDispatcherInterface` | The event dispatcher |

You depend on an `Internal` interface when you inject one. Interfaces marked `@stable` follow
the deprecation procedure; the others can change in a minor version. Check the upgrade notes
of each release.

Legacy classes are not services. To inject one, define it with a factory:

```yaml
  OxidEsales\Eshop\Core\Registry:
    class: OxidEsales\Eshop\Core\Registry

  OxidEsales\Eshop\Core\Config:
    factory: ['@OxidEsales\Eshop\Core\Registry', 'getConfig']
    public: true
```

Write factories and configurators in the array form `['@service', 'method']`. The short
form `'service:method'` still works in 2.0, but is deprecated.

(moduleservices-event-subscribers)=

## Event subscribers

Register a class that implements `EventSubscriberInterface` with the tag
`kernel.event_subscriber`:

```php
<?php

namespace Acme\Hello\EventSubscriber;

use OxidEsales\Eshop\Application\Model\Article;
use OxidEsales\EshopCommunity\Internal\Transition\ShopEvents\AfterModelUpdateEvent;
use Psr\Log\LoggerInterface;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;

class ArticleUpdatedSubscriber implements EventSubscriberInterface
{
    public function __construct(private LoggerInterface $logger)
    {
    }

    public static function getSubscribedEvents(): array
    {
        return [AfterModelUpdateEvent::class => 'onModelUpdated'];
    }

    public function onModelUpdated(AfterModelUpdateEvent $event): void
    {
        $model = $event->getModel();
        if ($model instanceof Article) {
            $this->logger->info(__METHOD__ . " - Article-ID '{$model->getId()}' was updated.");
        }
    }
}
```

```yaml
  Acme\Hello\EventSubscriber\:
    resource: 'src/EventSubscriber/*'
    tags: ['kernel.event_subscriber']
```

Events of the shop are listed in the {ref}`architecture overview <architecture-events>`.
The shop skips subscribers of a module that is not active in the current shop. A subscriber
that extends `AbstractShopAwareEventSubscriber` is also limited to the shops in which the
module is active.

Modules written for OXID 6.4 dispatch events with the old argument order,
`dispatch($eventName, $event)`; the dispatcher of 2.0 accepts both orders.

## Console commands

Tag a command class with `console.command` and give it a `description`, so that `php o3 list`
does not construct it:

```yaml
  Acme\Hello\Command\HelloCommand:
    tags:
      - { name: 'console.command', command: 'acme:hello', description: 'Prints a greeting.' }
```

The command, the `description` attribute and the shop-aware base class are described in
{ref}`The o3 console <console-writing-your-own-command>`. The command shows up
in `php o3 list` after the module is active and the container cache was rebuilt
(`php o3 cache:clear`).

## Health checks

The endpoint `GET /health` (JSON, for monitoring and Docker or Kubernetes probes) runs every
service tagged `oxid.health.check`. A module adds a check by implementing
`OxidEsales\EshopCommunity\Internal\Framework\Health\HealthCheckInterface`:

```php
<?php

namespace Acme\Hello\Health;

use OxidEsales\EshopCommunity\Internal\Framework\Health\HealthCheckInterface;

class GreeterApiCheck implements HealthCheckInterface
{
    public function getName(): string
    {
        return 'greeter_api';
    }

    public function isCritical(): bool
    {
        return false;       // a failing non-critical check only turns the status into "degraded"
    }

    public function check(): ?string
    {
        // throw on failure: the message goes to the log, never to the response
        return self::OK;
    }
}
```

```yaml
  Acme\Hello\Health\GreeterApiCheck:
    tags: ['oxid.health.check']
```

Checks run on every request to the endpoint, so keep them cheap. A critical failing check
gives status `fail` and HTTP 503; a non-critical one gives `degraded` and HTTP 200. A check
that cannot be loaded, or that reuses a name, is left out and logged.

## Other tags

| Tag | Extension point |
|---|---|
| `oxid.captcha.provider` | A CAPTCHA provider, see {ref}`Modules <modules-captcha-providers>` |
| `oxid.module.compatibility_analyser` | A rule of `module:check-compat` (core only) |
