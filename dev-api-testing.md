<a id="testing-api"></a>

# Testing API

<a id="fastsprout.testing.core.__all__"></a>

## \_\_all\_\_ `module-attribute`

```python
__all__ = ['given', 'then', 'when']
```

<a id="fastsprout.testing.core.given"></a>

## given

```python
given(description: str) -> FixtureStep
```

<a id="fastsprout.testing.core.then"></a>

## then

```python
then[**P, R](description: str) -> Callable[[Callable[P, R]], Callable[P, R]]
```

<a id="fastsprout.testing.core.when"></a>

## when

```python
when(description: str) -> FixtureStep
```

<a id="databases"></a>

## Databases

<a id="fastsprout.testing.data.sql.TestSQLDatabase"></a>

Own a test database and temporarily bind its selected entities.

<a id="fastsprout.testing.data.sql.TestSQLDatabase.__test__"></a>

## \_\_test\_\_ `class-attribute` `instance-attribute`

```python
__test__ = False
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.engine"></a>

## engine `instance-attribute`

```python
engine = engine
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.session"></a>

## session `instance-attribute`

```python
session = session
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.signpost"></a>

## signpost `instance-attribute`

```python
signpost = signpost
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.entities"></a>

## entities `instance-attribute`

```python
entities: tuple[SQLTestEntityable, ...] = tuple(entities)
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.dispose"></a>

## dispose `instance-attribute`

```python
dispose = dispose
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.resources"></a>

## resources `instance-attribute`

```python
resources: AsyncExitStack = AsyncExitStack()
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.active"></a>

## active `instance-attribute`

```python
active: bool = False
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.__init__"></a>

## \_\_init\_\_

```python
__init__(
    engine: AsyncEngine,
    session: async_sessionmaker[AsyncSession],
    signpost: S,
    entities: Sequence[SQLTestEntityable],
    *,
    dispose: bool = True,
) -> None
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.__aenter__"></a>

## \_\_aenter\_\_ `async`

```python
__aenter__() -> Self
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.bind"></a>

## bind

```python
bind() -> None
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.drop_tables"></a>

## drop\_tables `async`

```python
drop_tables() -> None
```

<a id="fastsprout.testing.data.sql.TestSQLDatabase.__aexit__"></a>

## \_\_aexit\_\_ `async`

```python
__aexit__(
    exc_type: type[BaseException] | None,
    exc: BaseException | None,
    traceback: TracebackType | None,
) -> None
```

<a id="fastsprout.testing.data.sqlite.sqlite"></a>

Create an isolated SQLite context; supplied engines stay caller-owned.

<a id="fastsprout.testing.data.postgresql.postgresql"></a>

Own a PostgreSQL container; pass configured factories for native options.

<a id="fastsprout.testing.data.mysql.mysql"></a>

Own a MySQL container with async sessions and selected entity tables.

<a id="fastsprout.testing.data.mariadb.mariadb"></a>

Reuse the MySQL context lifecycle with a MariaDB server.

<a id="fastsprout.testing.data.oracle.oracle"></a>

Own an Oracle Free container with async sessions and selected tables.

<a id="brokers"></a>

## Brokers

<a id="fastsprout.testing.events.rabbitmq.rabbitmq"></a>

Own a RabbitMQ container and adapter, preserving native configuration.

<a id="fastsprout.testing.events.nats.nats"></a>

Own a NATS container and adapter while retaining native configuration.

<a id="fastsprout.testing.events.kafka.kafka"></a>

Own a Kafka container while retaining native broker and consumer options.
