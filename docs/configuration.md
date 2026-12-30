# Configuration

:::note
You can find out more about event sourcing in the library 
[documentation](/docs/event-sourcing/latest). 
This documentation is limited to bundle integration and configuration.
:::

:::tip
We provide a [default configuration](installation.md#configuration-file) that should work for most projects.
:::

## Aggregate

A path must be specified for Event Sourcing to know where to look for your aggregates.
If you want you can use glob patterns to specify multiple paths.

```yaml
patchlevel_event_sourcing:
  aggregates: '%kernel.project_dir%/src/*/Domain'
```
Or use an array to specify multiple paths.

```yaml
patchlevel_event_sourcing:
  aggregates:
    - '%kernel.project_dir%/src/Hotel/Domain'
    - '%kernel.project_dir%/src/Room/Domain'
```

:::note
The library will automatically register all classes marked with the `#[Aggregate]` attribute in the specified paths.
:::

:::tip
If you want to learn more about aggregates, read the [library documentation](/docs/event-sourcing/latest/aggregate).
:::

## Events

A path must be specified for Event Sourcing to know where to look for your events.
If you want you can use glob patterns to specify multiple paths.

```yaml
patchlevel_event_sourcing:
  events: '%kernel.project_dir%/src/*/Domain/Event'
```
Or use an array to specify multiple paths.

```yaml
patchlevel_event_sourcing:
  events:
    - '%kernel.project_dir%/src/Hotel/Domain/Event'
    - '%kernel.project_dir%/src/Room/Domain/Event'
```

:::tip
If you want to learn more about events, read the [library documentation](/docs/event-sourcing/latest/events).
:::

## Custom Headers

If you want to implement custom headers for your application, you must specify the
paths to look for those headers.
If you want you can use glob patterns to specify multiple paths.

```yaml
patchlevel_event_sourcing:
  headers: '%kernel.project_dir%/src/*/Domain/Header'
```
Or use an array to specify multiple paths.

```yaml
patchlevel_event_sourcing:
  headers:
    - '%kernel.project_dir%/src/Hotel/Domain/Header'
    - '%kernel.project_dir%/src/Room/Domain/Header'
```

:::tip
If you want to learn more about custom headers, read the [library documentation](/docs/event-sourcing/latest/message/#custom-headers).
:::

## Metadata Cache

Aggregates, events and subscribers are described with attributes.
In production, meaning without `kernel.debug`, the registries and the metadata are cached
in php files in the build directory, which are created by `cache:warmup`.
This includes the hydrator metadata of your events, headers and aggregates with snapshots.
Until then, they are created on every request.
There is nothing to configure, the cache is renewed with every new build, e.g. by `cache:clear`.

:::note
With `kernel.debug`, nothing is cached, so that changes to your classes are picked up immediately.
:::

## Connection

You have to specify the connection url to the event store.

```yaml
patchlevel_event_sourcing:
  connection:
    url: '%env(EVENTSTORE_URL)%'
```

:::note
You can find out more about how to create a connection 
[here](https://www.doctrine-project.org/projects/doctrine-dbal/en/latest/reference/configuration.html)
:::

### Connection for Projections

Per default, our event sourcing connection is not available to use in your application.
But you can create a dedicated connection that you can use for your projections.

```yaml
patchlevel_event_sourcing:
  connection:
    url: '%env(EVENTSTORE_URL)%'
    provide_dedicated_connection: true
```

:::warning
If you use doctrine migrations, you should exclude you projection tables from the schema generation.
The schema is managed by the subscription engine and should not be managed by doctrine.
:::

:::tip
You can autowire the connection in your services like this:

```php
use Doctrine\DBAL\Connection;

class YourService
{
    public function __construct(
        private readonly Connection $projectionConnection,
    ) {
    }
}
```
:::

### Doctrine Bundle

If you have installed the [doctrine bundle](https://github.com/doctrine/DoctrineBundle),
you can also define the connection via doctrine and then use it in the store.

```yaml
doctrine:
    dbal:
        connections:
            eventstore:
                url: '%env(EVENTSTORE_URL)%'

patchlevel_event_sourcing:
    connection:
        service: doctrine.dbal.eventstore_connection
```

:::danger
Do not use the same connection for event sourcing and your projections,
otherwise you may run into transaction problems.
:::

:::warning
If you want to use the same connection as doctrine orm, then you have to set the flag `merge_orm_schema`. 
Otherwise you should avoid using the same connection as other tools.
:::

:::note
You can find out more about the dbal configuration 
[here](https://symfony.com/bundles/DoctrineBundle/current/configuration.html).
:::

If you are using Doctrine for your projections too, you need to create a dedicated connection for this.
You can do this by defining a new connection named `projection` in the `doctrine.yaml` file
and use the same connection url as for the event store.

```yaml
doctrine:
    dbal:
        connections:
            eventstore:
                url: '%env(EVENTSTORE_URL)%'
            projection:
                url: '%env(EVENTSTORE_URL)%'

patchlevel_event_sourcing:
    connection:
        service: doctrine.dbal.eventstore_connection
```

:::warning
You should exclude your projection tables from the schema generation.

```yaml
doctrine:
    dbal:
        schema_filter: ~^(projection_)~
```
:::

Then you can use this connection in your projections.
If you are using autowiring you can inject the right connection `Connection $projectionConnection` parameter name.
The prefix `projection` is used to identify the connection.

```php
namespace App\Projection;

use Doctrine\DBAL\Connection;
use Patchlevel\EventSourcing\Attribute\Projector;

#[Projector('my_projection')]
class MyProjection
{
    public function __construct(
        private readonly Connection $projectionConnection,
    ) {
    }
}
```
## Store

The store and schema is configurable.

### Change Store type

You can change the store type of the event store.

```yaml
patchlevel_event_sourcing:
    store:
        type: 'in_memory'
```
Following store types are available:

- `dbal_aggregate` *default (deprecated)*
- `dbal_stream` *recommended*
- `in_memory`
- `custom`

:::note
If you use `custom` store type, you need to set the service id under `patchlevel_event_sourcing.store.service`.
:::

### Change table Name

You can change the table name of the event store.

```yaml
patchlevel_event_sourcing:
    store:
        options:
            table_name: 'my_event_store'
```
### Read Only Mode

For `dbal_aggregate` and `dbal_stream` store types you can activate the read only mode.
Readings are possible, but if you try to write, an exception `StoreIsReadOnly` is thrown.

```yaml
patchlevel_event_sourcing:
    store:
        read_only: true
```

:::tip
This is useful if you have maintenance work on the event store and you want to avoid side effects.
:::

### Merge ORM Schema

You can also merge the schema with doctrine orm. You have to set the following flag for this:

```yaml
patchlevel_event_sourcing:
    store:
        merge_orm_schema: true
```

:::warning
If you want to merge the schema, then the same doctrine connection must be used as with the doctrine orm. 
Otherwise errors may occur!
:::

:::note
All schema relevant commands are removed if you activate this option. You should use the doctrine commands then.
:::

:::tip
If you want to learn more about store, read the [library documentation](/docs/event-sourcing/latest/store).
:::

### Kernel Reset

Only available in `in_memory` store. If you want to reset the store after each kernel request, you can activate this option.
So you can avoid side effects between the tests.

```yaml
patchlevel_event_sourcing:
    store:
        kernel_reset: true
```
### Data Migration

If you want to migrate from your current store to a new store, you can use the following configuration.
This register a new store and a new cli command `event-sourcing:store:migrate`.
You can define translators to translate the old events to the new store.
Here is an example for a migration from `dbal_aggregate` to `dbal_stream`.

```yaml
patchlevel_event_sourcing:
    store:
        migrate_to_new_store:
            type: 'dbal_stream'
            options:
                table_name: 'my_stream_store'
            translators:
              - Patchlevel\EventSourcing\Message\Translator\AggregateToStreamHeaderTranslator
```

:::danger
Make sure that you use different table names for the old and new store.
Otherwise your event store will be destroyed.
:::

:::tip
Set the `read_only` flag to `true` for the old store to avoid side effects
and missing events during the migration.
:::

## Migration

You can use [doctrine migrations](https://www.doctrine-project.org/projects/migrations.html) to manage the schema.

```yaml
patchlevel_event_sourcing:
    migration:
        namespace: EventSourcingMigrations
        path: "%kernel.project_dir%/migrations"
```
## Subscription

:::tip
You can find out more about subscriptions in the library 
[documentation](/docs/event-sourcing/latest/subscription).
:::

### Store

You can change where the subscription engine stores its necessary information about the subscription.
Default is `dbal`, which means it stores it in the same DB that is used by the dbal event store.

Otherwise you can choose between the following stores:

- `dbal` *default*
- `in_memory`
- `static_in_memory`
- `custom`

```yaml
patchlevel_event_sourcing:
  subscription:
    store: 
      type: 'custom' # default is 'dbal'
      service: 'my_subscription_store'
      options:
        table_name: 'my_subscription_store'
```

:::tip
If you are using the [doctrine-test-bundle](https://github.com/dmaicher/doctrine-test-bundle),
you can use the `static_in_memory` store for testing.
:::

### Retry Strategies

If a subscriber throws an error, the subscription engine can retry it later instead of leaving it in an error state.
You can define one or more named retry strategies and choose which one is used by default.

```yaml
patchlevel_event_sourcing:
    subscription:
        retry_strategies:
            default:
                type: clock_based
                options:
                    base_delay: 5
                    delay_factor: 2
                    max_attempts: 5
            no_retry:
                type: no_retry
        default_retry_strategy: default
```

The following strategy types are available:

- `clock_based`: retries with an increasing delay based on the clock. Configurable via `base_delay` (seconds),
  `delay_factor` and `max_attempts`.
- `no_retry`: never retries.
- `custom`: use your own strategy. You need to set the `service` id to a service implementing the
  `Patchlevel\EventSourcing\Subscription\RetryStrategy\RetryStrategy` interface.

```yaml
patchlevel_event_sourcing:
    subscription:
        retry_strategies:
            my_strategy:
                type: custom
                service: my_retry_strategy_service
        default_retry_strategy: my_strategy
```

:::note
If you don't configure anything, a `default` (`clock_based`) and a `no_retry` strategy are registered and `default` is used.
:::

:::tip
You can select the retry strategy per subscriber. If you want to learn more about retry strategies, read the
[library documentation](/docs/event-sourcing/latest/subscription/#retry-strategy).
:::

### Catch Up

If aggregates are used in the processors and new events are generated there,
then they are not part of the current subscription engine `run` and will only be processed during the next run or boot.
This is usually not a problem in dev or prod environment because a worker is used
and these events will be processed at some point. But in testing it is not so easy.
For this reason, you can activate the `catch_up` option.

```yaml
patchlevel_event_sourcing:
    subscription:
        catch_up: true
```

You can also limit how many messages are processed per catch up run with the `limit` option.

```yaml
patchlevel_event_sourcing:
    subscription:
        catch_up:
            limit: 100
```
### Throw on Error

You can activate the `throw_on_error` option to throw an exception if a subscription engine run has an error.
This is useful for testing or development to get directly feedback if something is wrong.

```yaml
patchlevel_event_sourcing:
    subscription:
        throw_on_error: true
```

:::warning
This option should not be used in production. The normal behavior is to log the error and continue.
:::

### Run After Aggregate Save

If you want to run the subscription engine after an aggregate is saved, you can activate this option.
This is useful for testing or development, so you don't have run a worker to process the events.

```yaml
patchlevel_event_sourcing:
    subscription:
        run_after_aggregate_save: true
```

You can also restrict which subscribers are run and limit how many messages are processed.
Use `ids` and `groups` to only run specific subscribers and `limit` to cap the number of processed messages.

```yaml
patchlevel_event_sourcing:
    subscription:
        run_after_aggregate_save:
            ids:
                - 'profile_projection'
            groups:
                - 'default'
            limit: 100
```

:::note
If `ids` and `groups` are empty, all subscribers are run.
:::
### Auto Setup

If you want to automatically setup the subscription engine, you can activate this option.
This is useful for development, so you don't have to setup the subscription engine manually.

```yaml
patchlevel_event_sourcing:
    subscription:
        auto_setup: true
```

:::note
This works only before each http requests and not if you use the console commands.
:::

You can restrict the setup to specific subscribers with `ids` and `groups`.
With `exclude_url` you can define a regex for urls that should not trigger the auto setup.
By default the symfony internal routes (`^/_(wdt|profiler|error)`) are excluded.

```yaml
patchlevel_event_sourcing:
    subscription:
        auto_setup:
            ids:
                - 'profile_projection'
            groups:
                - 'default'
            exclude_url: '^/_(wdt|profiler|error)'
```

### Rebuild After File Change

If you want to rebuild the subscription engine after a file change, you can activate this option.
This is also useful for development, so you don't have to rebuild the projections manually.

```yaml
patchlevel_event_sourcing:
    subscription:
        rebuild_after_file_change: true
```

:::note
This works only before each http requests and not if you use the console commands.
:::

:::tip
This is using the cache system to store the latest file change time. You can change the cache pool with the `cache_pool` option.
:::

With `exclude_url` you can define a regex for urls that should not trigger the rebuild.
By default the symfony internal routes (`^/_(wdt|profiler|error)`) are excluded.

```yaml
patchlevel_event_sourcing:
    subscription:
        rebuild_after_file_change:
            cache_pool: cache.app
            exclude_url: '^/_(wdt|profiler|error)'
```

### Gap Detection

Depending on the database you are using for the eventstore it may be happening that your subscriptions are skipping some
events. This is due to how auto-increments work in these databases in combination with e.g. longer open transactions.
Even when not working with longer open transactions, this may occur if load is high on the database. We already have a
locking mechanism in place to prevent this behaviour which throttles write speed. Gap Detection operates different, it
checks if a gap between the last message handled and the current message is present. If so it waits a reasonable amount
of time and re-fetches the message. This results into slower updates for the subscriptions but creates more resilience.

```yaml
patchlevel_event_sourcing:
    subscription:
        gap_detection: ~
```

:::note
For more context you can read more about this in [this issue](https://github.com/patchlevel/event-sourcing/issues/727#issuecomment-2757297536).
:::

:::tip
You can use both techniques locking and gap detecion to mitigate gaps happening in the subscriptions.
:::

You can also define how often the gap detection should re-check the gap and how long it should wait, in this example we
instantly retry the first time, then we wait 500ms and after that we check a last time after 1 second.

```yaml
patchlevel_event_sourcing:
    subscription:
        gap_detection:
            retries_in_ms: [0, 500, 1000]
```
Another config option is to define the detection window. The option defines the timeframe from now if we should check
for a gap. It's defined as an [DateInterval](https://www.php.net/manual/en/class.dateinterval.php) so you need to
provide a valid `string` for it.

```yaml
patchlevel_event_sourcing:
    subscription:
        gap_detection:
            detection_window: 'PT5M'
```
## Command Bus

You can enable the command bus integration to use your aggregates as command handlers.
For this bundle we provide only a symfony messenger integration, so you have to define the bus in the messenger configuration.

```yaml
framework:
    messenger:
        default_bus: command.bus
        buses:
            command.bus: ~
```
After this, you need to define the command bus in the event sourcing configuration.
This will automatically register the aggregate handlers for the symfony messenger,
so you can handle commands with your aggregates.

```yaml
patchlevel_event_sourcing:
    command_bus:
        service: command.bus
```

:::note
You can find out more about the command bus and the aggregate handlers [here](/docs/event-sourcing/latest/command-bus).
:::

### Register Aggregate Handlers

By default the aggregate command handlers are automatically registered for the configured messenger bus.
If you want to register them yourself, you can disable this behaviour.

```yaml
patchlevel_event_sourcing:
    command_bus:
        service: command.bus
        register_aggregate_handlers: false
```

### Instant Retry

You can define the default instant retry configuration for the command bus.
This will be used if you don't define a retry configuration for a specific command.

```yaml
patchlevel_event_sourcing:
    command_bus:
        instant_retry:
            default_max_retries: 3
            default_exceptions:
                - Patchlevel\EventSourcing\Repository\AggregateOutdated
```

:::note
You can find out more about instant retry [here](/docs/event-sourcing/latest/command-bus/#instant-retry).
:::

### Async Commands

Commands can also be handled in the background by a messenger worker.
Define a transport and route the commands that should be handled asynchronously to it.
All other commands are still handled in the current process.

```yaml
framework:
    messenger:
        default_bus: command.bus
        buses:
            command.bus: ~
        transports:
            async: '%env(MESSENGER_TRANSPORT_DSN)%'
        routing:
            App\Profile\Command\ChangeName: async
```
You still dispatch the command with our command bus. The aggregate handlers are registered as messenger handlers,
so the worker finds them on its own.

```bash
bin/console messenger:consume async
```

:::note
You can find out more about transports, routing and workers in
the [symfony documentation](https://symfony.com/doc/current/messenger.html#transports-async-queued-messages).
:::

#### Retry

The [instant retry](#instant-retry) does not apply to async commands. It only prevents the race in a synchronous process,
the messenger has better options for that. By default, a failed command is retried three times with an increasing delay.
You can change this with the retry strategy of the transport.

```yaml
framework:
    messenger:
        transports:
            async:
                dsn: '%env(MESSENGER_TRANSPORT_DSN)%'
                retry_strategy:
                    max_retries: 5
                    delay: 500
                    multiplier: 2
```
This also covers multiple workers that handle commands for the same aggregate at the same time. Only one of them can store
its events, the others fail with `AggregateOutdated` and are retried. Nothing was stored in this case.

:::tip
With many commands for the same aggregate you can also route them to a transport of their own that is consumed by a single
worker, then there is no conflict between them.
:::

#### Repeated Commands

An async command can be handled more than once. This happens if something fails after the events were stored:
the worker is killed before it acknowledges the command, or a synchronous listener or subscriber throws an exception.
The command is then handled again, by the retry strategy or later with `messenger:failed:retry`,
and the events are recorded again.

If this is a problem for a command, give it a unique reference and let the aggregate ignore the ones it already knows.

```php
namespace App\Account;

use App\Account\Command\Deposit;
use App\Account\Event\MoneyDeposited;
use Patchlevel\EventSourcing\Aggregate\BasicAggregateRoot;
use Patchlevel\EventSourcing\Attribute\Aggregate;
use Patchlevel\EventSourcing\Attribute\Apply;
use Patchlevel\EventSourcing\Attribute\Handle;
use Patchlevel\EventSourcing\Attribute\Id;

#[Aggregate('account')]
final class Account extends BasicAggregateRoot
{
    #[Id]
    private AccountId $id;
    /** @var array<string, true> */
    private array $references = [];

    #[Handle]
    public function deposit(Deposit $command): void
    {
        if (isset($this->references[$command->reference])) {
            return;
        }

        $this->recordThat(new MoneyDeposited($this->id, $command->amount, $command->reference));
    }

    #[Apply]
    protected function applyMoneyDeposited(MoneyDeposited $event): void
    {
        $this->references[$event->reference] = true;
    }
}
```

:::warning
Do not dispatch async commands within an open database transaction. The command is sent right away, so the worker can
handle it before the transaction is committed and does not find the aggregate, and it handles the command even if
the transaction is rolled back. Only a doctrine transport that uses the same connection takes part in the transaction.
:::

## Query Bus

You can enable the query bus integration to use queries to retrieve data from your system. For this bundle we provide
only a symfony messenger integration, so you have to define the bus in the messenger configuration.

```yaml
framework:
    messenger:
        buses:
            query.bus: ~
```
After this, you need to define the query bus in the event sourcing configuration.
This will automatically register the handlers for the symfony messenger, so you can handle queries in your services.

```yaml
patchlevel_event_sourcing:
    query_bus:
        service: query.bus
```

:::note
You can find out more about the query bus [here](/docs/event-sourcing/latest/query-bus).
:::

## Event Bus

You can enable the event bus to listen for events and messages synchronously.
But you should consider using the subscription engine for this.

```yaml
patchlevel_event_sourcing:
    event_bus: ~
```

:::note
Default is the patchlevel [event bus](/docs/event-sourcing/latest/event-bus).
:::

### Patchlevel (Default) Event Bus

First of all we have our own default event bus.
This works best with the library, as the `#[Subscribe]` attribute is used there, among other things.

```yaml
patchlevel_event_sourcing:
    event_bus:
        type: default
```

:::note
You don't have to specify this as it is the default value.
:::

### Symfony Event Bus

But you can also use [Symfony Messenger](https://symfony.com/doc/current/messenger.html).
To do this, you first have to define a suitable message bus.
This must be "allow_no_handlers" so that this messenger can be an event bus according to the definition.

```yaml
# messenger.yaml
framework:
    messenger:
        buses:
            event.bus:
                default_middleware: allow_no_handlers
```
We can then use this messenger or event bus in event sourcing:

```yaml
patchlevel_event_sourcing:
    event_bus:
        type: symfony
        service: event.bus
```
Since the event bus was replaced, event sourcing own attributes no longer work.
You use the Symfony attributes instead.

```php
use Patchlevel\EventSourcing\EventBus\Message;
use Symfony\Component\Messenger\Attribute\AsMessageHandler;

#[AsMessageHandler('event.bus')]
class SmsNotificationHandler
{
    public function __invoke(Message $message): void
    {
        if (!$message instanceof GuestIsCheckedIn) {
            return;
        }

        // ... do some work - like sending an SMS message!
    }
}
```
### PSR-14 Event Bus

You can also use any other event bus that implements the [PSR-14](https://www.php-fig.org/psr/psr-14/) standard.

```yaml
patchlevel_event_sourcing:
    event_bus:
        type: psr14
        service: my.event.bus.service
```

:::note
Like the Symfony event bus, the event sourcing attributes no longer work here.
You have to use the system that comes with the respective psr14 implementation.
:::

### Custom Event Bus

You can also use your own event bus that implements the `Patchlevel\EventSourcing\EventBus\EventBus` interface.

```yaml
patchlevel_event_sourcing:
    event_bus:
        type: custom
        service: my.event.bus.service
```

:::note
Like the Symfony event bus, the event sourcing attributes no longer work here.
You have to use the system that comes with the respective custom implementation.
:::

## Snapshot

You can use symfony cache to define the target of the snapshot store.

```yaml
framework:
    cache:
        default_redis_provider: 'redis://localhost'
        pools:
            event_sourcing.cache:
                adapter: cache.adapter.redis
```
After this, you need define the snapshot store.
Symfony cache implement the psr6 interface, so we need choose this type
and enter the id from the cache service.

```yaml
patchlevel_event_sourcing:
    snapshot_stores:
        default:
            service: event_sourcing.cache
```

You can also choose the store type. The following types are available:

- `psr6` *default*
- `psr16`
- `custom`

```yaml
patchlevel_event_sourcing:
    snapshot_stores:
        default:
            type: psr16
            service: event_sourcing.cache
```

:::note
If you use the `custom` type, the `service` has to implement the
`Patchlevel\EventSourcing\Snapshot\SnapshotStore` interface.
:::

Finally, you have to tell the aggregate that it should use this snapshot store.

```php
namespace App\Profile\Domain;

use Patchlevel\EventSourcing\Aggregate\BasicAggregateRoot;
use Patchlevel\EventSourcing\Attribute\Aggregate;
use Patchlevel\EventSourcing\Attribute\Snapshot;

#[Aggregate(name: 'profile')]
#[Snapshot('default')]
final class Profile extends BasicAggregateRoot
{
    // ...
}
```

:::note
You can find out more about snapshots [here](/docs/event-sourcing/latest/snapshots).
:::

## Cryptography

You can use the library to encrypt and decrypt personal data.
For this you need to enable the crypto shredding.

```yaml
patchlevel_event_sourcing:
    cryptography:
      use_encrypted_field_name: true
```

:::tip
You should activate `use_encrypted_field_name` to mark the fields that are encrypted.
That allows you later to migrate not encrypted fields to encrypted fields.
If you have already encrypted fields, you can activate `fallback_to_field_name` to use the old field name as fallback.
:::

If you want to use another algorithm, you can specify this here:

```yaml
patchlevel_event_sourcing:
    cryptography:
        algorithm: 'aes-256-gcm'
```

:::note
You can find out more about personal data [here](/docs/event-sourcing/latest/personal-data).
:::

## Hydrator

You can enable the extension based hydrator, which replaces the legacy metadata hydrator.

```yaml
patchlevel_event_sourcing:
    hydrator: ~
```

### Default Lazy

You can enable lazy hydration by default. This means that values are only hydrated when they are accessed.

```yaml
patchlevel_event_sourcing:
    hydrator:
        default_lazy: true
```

### Cryptography

The hydrator brings its own cryptography extension to encrypt and decrypt personal data.
You can enable it and optionally choose the algorithm.

```yaml
patchlevel_event_sourcing:
    hydrator:
        cryptography:
            enabled: true
            algorithm: 'aes-256-gcm'
```

### Lifecycle

You can enable the lifecycle extension to run lifecycle hooks during hydration.

```yaml
patchlevel_event_sourcing:
    hydrator:
        lifecycle:
            enabled: true
```

## Clock

The clock is used to return the current time as DateTimeImmutable.

### Freeze Clock

You can freeze the clock for testing purposes:

```yaml
when@test:
    patchlevel_event_sourcing:
        clock:
            freeze: '2020-01-01 22:00:00'
```

:::note
If freeze is not set, then the system clock is used.
:::

### Symfony Clock

Since symfony 6.2 there is a [clock](https://symfony.com/doc/current/components/clock.html) implementation
based on psr-20 that you can use.

```bash
composer require symfony/clock
```
```yaml
patchlevel_event_sourcing:
    clock:
        service: 'clock'
```
### PSR-20

You can also use your own implementation of your choice.
They only have to implement the interface of the [psr-20](https://www.php-fig.org/psr/psr-20/).
You can then specify this service here:

```yaml
patchlevel_event_sourcing:
    clock:
        service: 'my_own_clock_service'
```