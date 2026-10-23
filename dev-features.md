<a id="features"></a>

# Features

FastSprout is organized in layers so an application can use the pieces it needs.

<a id="core"></a>

## Core

[`BaseSchema`](https://github.com/FastSprout/fastsprout/wiki/dev-api-core) and typed fields describe input and output data.
[`Actionable`](https://github.com/FastSprout/fastsprout/wiki/dev-api-core) gives class and function actions the same typed call
shape. DTO visibility controls which fields are readable or writable. Start with
the [typed action guide](https://github.com/FastSprout/fastsprout/wiki/dev-getting-started) or the [core examples](https://github.com/FastSprout/fastsprout/wiki/dev-learn-examples-index).

<a id="data"></a>

## Data

`DataR` routes entities to their persistence implementations. Streams and joins
allow typed data processing, including an in-memory joined stream. Install the
`data-sql` extra for SQL-backed examples. See the [data API](https://github.com/FastSprout/fastsprout/wiki/dev-api-data) and
[SQL API](https://github.com/FastSprout/fastsprout/wiki/dev-api-sql).

<a id="events"></a>

## Events

`EventBus` delivers events through Bubus, asyncio.Queue, RabbitMQ, NATS, or Kafka. The
`pub` and `sub` decorators connect actions and handlers to a bus. Install
`events` for local brokers, `events-rabbit` for RabbitMQ, or `events-nats`
for NATS, or `events-kafka` for Kafka. See the [events guide](https://github.com/FastSprout/fastsprout/wiki/dev-guide-events),
[events examples](https://github.com/FastSprout/fastsprout/wiki/dev-learn-examples-index), and
[events API](https://github.com/FastSprout/fastsprout/wiki/dev-api-events).

<a id="testing"></a>

## Testing

Typed pytest phases share setup and assertions. Database and broker contexts
prepare isolated test resources and clean them up on exit. See the
[testing guide](https://github.com/FastSprout/fastsprout/wiki/dev-guide-testing) and [testing API](https://github.com/FastSprout/fastsprout/wiki/dev-api-testing).
