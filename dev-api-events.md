<a id="events-api"></a>

# Events API

<a id="fastsprout.events.ALL_COMPLETED"></a>

## ALL\_COMPLETED `module-attribute`

```python
ALL_COMPLETED: Final[Literal['ALL_COMPLETED']] = asyncio.ALL_COMPLETED
```

<a id="fastsprout.events.FIRST_COMPLETED"></a>

## FIRST\_COMPLETED `module-attribute`

```python
FIRST_COMPLETED: Final[Literal['FIRST_COMPLETED']] = asyncio.FIRST_COMPLETED
```

<a id="fastsprout.events.FIRST_EXCEPTION"></a>

## FIRST\_EXCEPTION `module-attribute`

```python
FIRST_EXCEPTION: Final[Literal['FIRST_EXCEPTION']] = asyncio.FIRST_EXCEPTION
```

<a id="fastsprout.events.__all__"></a>

## \_\_all\_\_ `module-attribute`

```python
__all__ = [
    "ALL_COMPLETED",
    "FIRST_COMPLETED",
    "FIRST_EXCEPTION",
    "Event",
    "EventBus",
    "EventResult",
    "EventState",
    "EventStatesGroup",
    "ScheduleEvent",
    "pub",
    "sub",
]
```

<a id="fastsprout.events.EventBus"></a>

## EventBus

<a id="fastsprout.events.EventBus.brokers"></a>

### brokers `instance-attribute`

```python
brokers: tuple[Brokerable, ...]
```

<a id="fastsprout.events.EventBus.middleware"></a>

### middleware `instance-attribute`

```python
middleware: list[Callable[[EventState[Eventable]], Awaitable[None]]] = [
    item.resolve(self) for item in middleware or ()
]
```

<a id="fastsprout.events.EventBus.schedules"></a>

### schedules `instance-attribute`

```python
schedules: list[Callable[[], Awaitable[None]]] = []
```

<a id="fastsprout.events.EventBus.__init__"></a>

### \_\_init\_\_

```python
__init__(
    *brokers: Brokerable,
    middleware: Sequence[MiddlewareBindable] | None = None,
)
```

<a id="fastsprout.events.EventBus.get"></a>

### get `async`

```python
get[E: Eventable](event_type: type[E]) -> AsyncIterator[EventState[E]]
```

```python
get[E: Eventable](event: E) -> EventState[E] | None
```

```python
get(*events: *ETs) -> EventStatesGroup[*ETs,]
```

```python
get(*items: Any) -> Any
```

<a id="fastsprout.events.EventBus.subscribe"></a>

### subscribe

```python
subscribe[E: Event](
    event_type: type[E],
    handler: NullableActionable[E, Any]
    | Actionable[E, Any]
    | SequenceActionable[E, Any],
) -> None
```

<a id="fastsprout.events.EventBus.retract"></a>

### retract `async`

```python
retract[E: Eventable](state: EventState[E]) -> bool
```

<a id="fastsprout.events.EventBus.publish"></a>

### publish `async`

```python
publish[E: Eventable](event: E) -> EventState[E]
```

```python
publish(*events: *ETs) -> EventStatesGroup[*ETs,]
```

```python
publish(*events: *ETs) -> EventStatesGroup | EventState
```

<a id="fastsprout.events.EventBus.run_middleware"></a>

### run\_middleware `async`

```python
run_middleware(state: EventState[Eventable]) -> None
```

<a id="fastsprout.events.EventBus.as_completed"></a>

### as\_completed `async`

```python
as_completed[E: Eventable](
    event_states_group: EventStatesGroup[*tuple[E, ...],],
) -> AsyncIterator[EventState[E]]
```

<a id="fastsprout.events.EventBus.__call__"></a>

### \_\_call\_\_

```python
__call__(*events: *ETs) -> EventGroupInBus[*ETs,]
```

<a id="fastsprout.events.EventBus.schedule"></a>

### schedule

```python
schedule[Result](
    on: str | timedelta, action: Callable[[], Awaitable[Result]]
) -> None
```

<a id="fastsprout.events.EventBus.run_schedule"></a>

### run\_schedule `async` `staticmethod`

```python
run_schedule[Result](
    on: str | timedelta, action: Callable[[], Awaitable[Result]]
) -> None
```

<a id="fastsprout.events.EventBus.scheduler"></a>

### scheduler `async`

```python
scheduler() -> AsyncIterator[None]
```

<a id="fastsprout.events.EventBus.add_middleware"></a>

### add\_middleware

```python
add_middleware[E: Eventable, **P](
    middleware: type[EventsMiddlewareFactoryable[E, P]],
    *args: P.args,
    **kwargs: P.kwargs,
) -> None
```

<a id="fastsprout.events.Event"></a>

## Event

Bases: `BaseSchema`

<a id="fastsprout.events.Event.model_config"></a>

### model\_config `class-attribute`

```python
model_config: ConfigDict = ConfigDict(arbitrary_types_allowed=True)
```

<a id="fastsprout.events.Event.__event_id__"></a>

### \_\_event\_id\_\_ `property`

```python
__event_id__: UUID
```

<a id="fastsprout.events.Event.from_transport"></a>

### from\_transport `classmethod`

```python
from_transport(payload: str, event_id: UUID) -> Self
```

Restore the sender's identity when decoding a transported event.

<a id="fastsprout.events.EventResult"></a>

## EventResult

Bases: `tuple[list[R], list[Future[Any]]]`, `Generic[E, R]`

<a id="fastsprout.events.EventResult.state"></a>

### state `instance-attribute`

```python
state: EventState[E] = event_state
```

<a id="fastsprout.events.EventResult.schema"></a>

### schema `instance-attribute`

```python
schema: type[R] | None = schema
```

<a id="fastsprout.events.EventResult.success_events"></a>

### success\_events `instance-attribute`

```python
success_events: list[R] = self[0]
```

<a id="fastsprout.events.EventResult.pending_events"></a>

### pending\_events `instance-attribute`

```python
pending_events: list[Future[Any]] = self[1]
```

<a id="fastsprout.events.EventResult.error_events"></a>

### error\_events `instance-attribute`

```python
error_events: list[BaseException] = []
```

<a id="fastsprout.events.EventResult.completion_count"></a>

### completion\_count `instance-attribute`

```python
completion_count: int = 0
```

<a id="fastsprout.events.EventResult.seen_completions"></a>

### seen\_completions `instance-attribute`

```python
seen_completions: int = 0
```

<a id="fastsprout.events.EventResult.seen_errors"></a>

### seen\_errors `instance-attribute`

```python
seen_errors: int = 0
```

<a id="fastsprout.events.EventResult.views"></a>

### views `instance-attribute`

```python
views: dict[type[Schema], EventResult[E, Any]] = {}
```

<a id="fastsprout.events.EventResult.errors"></a>

### errors `property`

```python
errors: tuple[BaseException, ...]
```

<a id="fastsprout.events.EventResult.__new__"></a>

### \_\_new\_\_

```python
__new__(event_state: EventState[E], schema: type[R] | None = None) -> Self
```

<a id="fastsprout.events.EventResult.__init__"></a>

### \_\_init\_\_

```python
__init__(event_state: EventState[E], schema: type[R] | None = None) -> None
```

<a id="fastsprout.events.EventResult.__eq__"></a>

### \_\_eq\_\_

```python
__eq__(other: object) -> bool
```

<a id="fastsprout.events.EventResult.__ne__"></a>

### \_\_ne\_\_

```python
__ne__(other: object) -> bool
```

<a id="fastsprout.events.EventResult.__hash__"></a>

### \_\_hash\_\_

```python
__hash__() -> int
```

<a id="fastsprout.events.EventResult.__repr__"></a>

### \_\_repr\_\_

```python
__repr__() -> str
```

<a id="fastsprout.events.EventResult.add_pending"></a>

### add\_pending

```python
add_pending(future: Future[Any]) -> None
```

<a id="fastsprout.events.EventResult.route"></a>

### route

```python
route[S: Schema](schema: type[S]) -> EventResult[E, S]
```

<a id="fastsprout.events.EventResult.select"></a>

### select

```python
select(value: Any) -> list[R]
```

<a id="fastsprout.events.EventResult.complete"></a>

### complete

```python
complete(future: Future[Any]) -> None
```

<a id="fastsprout.events.EventResult.wait"></a>

### wait `async`

```python
wait(
    *,
    return_when: ReturnWhenLiteral = ALL_COMPLETED,
    timeout: float | None = None,
) -> Self
```

<a id="fastsprout.events.EventResult.completed"></a>

### completed

```python
completed(
    return_when: ReturnWhenLiteral, seen_completions: int, seen_errors: int
) -> bool
```

<a id="fastsprout.events.EventResult.__iter__"></a>

### \_\_iter\_\_

```python
__iter__() -> Iterator[list[Any]]
```

<a id="fastsprout.events.EventState"></a>

## EventState

<a id="fastsprout.events.EventState.event_value"></a>

### event\_value `instance-attribute`

```python
event_value = event
```

<a id="fastsprout.events.EventState.event_result"></a>

### event\_result `instance-attribute`

```python
event_result: EventResult[E] = EventResult(self)
```

<a id="fastsprout.events.EventState.event"></a>

### event `property`

```python
event: E
```

<a id="fastsprout.events.EventState.result"></a>

### result `property`

```python
result: EventResult[E]
```

<a id="fastsprout.events.EventState.__init__"></a>

### \_\_init\_\_

```python
__init__(event: E) -> None
```

<a id="fastsprout.events.EventState.__repr__"></a>

### \_\_repr\_\_

```python
__repr__() -> str
```

<a id="fastsprout.events.EventState.wait"></a>

### wait `async`

```python
wait[R: Schema](
    schema: type[R],
    *,
    return_when: ReturnWhenLiteral = ALL_COMPLETED,
    timeout: float | None = None,
) -> EventResult[E, R]
```

```python
wait(
    schema: None = None,
    *,
    return_when: ReturnWhenLiteral = ALL_COMPLETED,
    timeout: float | None = None,
) -> EventResult[E]
```

```python
wait(
    schema: type[Schema] | None = None,
    *,
    return_when: ReturnWhenLiteral = ALL_COMPLETED,
    timeout: float | None = None,
) -> EventResult[E]
```

<a id="fastsprout.events.EventStatesGroup"></a>

## EventStatesGroup

<a id="fastsprout.events.EventStatesGroup.event_states"></a>

### event\_states `instance-attribute`

```python
event_states = event_states
```

<a id="fastsprout.events.EventStatesGroup.__init__"></a>

### \_\_init\_\_

```python
__init__(*event_states: EventState[Eventable]) -> None
```

<a id="fastsprout.events.EventStatesGroup.__iter__"></a>

### \_\_iter\_\_

```python
__iter__() -> Iterator[EventState[Eventable]]
```

<a id="fastsprout.events.EventStatesGroup.__repr__"></a>

### \_\_repr\_\_

```python
__repr__() -> str
```

<a id="fastsprout.events.ScheduleEvent"></a>

## ScheduleEvent

Bases: `Event`

<a id="fastsprout.events.ScheduleEvent.__when__"></a>

### \_\_when\_\_ `class-attribute`

```python
__when__: timedelta
```

<a id="fastsprout.events.pub"></a>

## pub

```python
pub(
    *, bus: EventBus = Depends(), on: str | timedelta
) -> SchedulePubDecoratorable
```

```python
pub(*, bus: EventBus = Depends(), on: None = None) -> PubDecoratorable
```

```python
pub(
    *, bus: EventBus = Depends(), on: str | timedelta | None = None
) -> PubDecoratorable | SchedulePubDecoratorable
```

<a id="fastsprout.events.sub"></a>

## sub

```python
sub[T: Event, R: Schema](
    *event_types: type[T], bus: EventBus = Depends()
) -> SubDecoratorable
```

<a id="fastsprout.events.backend.rabbitmq.__all__"></a>

## \_\_all\_\_ `module-attribute`

```python
__all__ = ['RabbitMQBroker']
```

<a id="fastsprout.events.backend.rabbitmq.RabbitMQBroker"></a>

## RabbitMQBroker

Bases: `TransportBroker`

<a id="fastsprout.events.backend.rabbitmq.RabbitMQBroker.native"></a>

### native `instance-attribute`

```python
native = native
```

<a id="fastsprout.events.backend.rabbitmq.RabbitMQBroker.route"></a>

### route `instance-attribute`

```python
route = route
```

<a id="fastsprout.events.backend.rabbitmq.RabbitMQBroker.subscription"></a>

### subscription `instance-attribute`

```python
subscription = subscription
```

<a id="fastsprout.events.backend.rabbitmq.RabbitMQBroker.__init__"></a>

### \_\_init\_\_

```python
__init__(
    native: RabbitBroker,
    *,
    route: Callable[[type[Eventable]], str] = event_route,
    subscription: Callable[
        [type[Event], Callable[[EventMessage], Awaitable[None]]],
        Callable[[], Awaitable[None]],
    ]
    | None = None,
) -> None
```

<a id="fastsprout.events.backend.rabbitmq.RabbitMQBroker.connect"></a>

### connect `async`

```python
connect() -> None
```

<a id="fastsprout.events.backend.rabbitmq.RabbitMQBroker.register"></a>

### register

```python
register(
    event_type: type[Event], handler: Callable[[EventMessage], Awaitable[None]]
) -> Callable[[], Awaitable[None]]
```

<a id="fastsprout.events.backend.rabbitmq.RabbitMQBroker.send"></a>

### send `async`

```python
send(message: EventMessage, event_type: type[Eventable]) -> None
```

<a id="fastsprout.events.backend.rabbitmq.RabbitMQBroker.stop"></a>

### stop `async`

```python
stop() -> None
```

<a id="fastsprout.events.backend.in_memory.__all__"></a>

## \_\_all\_\_ `module-attribute`

```python
__all__ = ['InMemoryBroker']
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker"></a>

## InMemoryBroker

Bases: `Brokerable`

Route events through an in-memory bubus bus.

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.bus"></a>

### bus `instance-attribute`

```python
bus = bus
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.registered"></a>

### registered `instance-attribute`

```python
registered: bool = False
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.handlers"></a>

### handlers `instance-attribute`

```python
handlers: list[tuple[type[Event], Callable[[Event], Awaitable[object]]]] = []
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.states"></a>

### states `instance-attribute`

```python
states: dict[UUID, EventState[Any]] = {}
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.tasks"></a>

### tasks `instance-attribute`

```python
tasks: dict[UUID, list[Task[Any]]] = {}
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.processing"></a>

### processing `instance-attribute`

```python
processing: dict[UUID, Task[None]] = {}
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.starts"></a>

### starts `instance-attribute`

```python
starts: dict[UUID, Future[None]] = {}
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.started"></a>

### started `instance-attribute`

```python
started: set[UUID] = set()
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.__init__"></a>

### \_\_init\_\_

```python
__init__(bus: EventBus | None = None) -> None
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.native_bus"></a>

### native\_bus

```python
native_bus() -> BubusEventBus
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.subscribe"></a>

### subscribe

```python
subscribe[E: Event](
    event_type: type[E],
    handler: NullableActionable[E, Any]
    | Actionable[E, Any]
    | SequenceActionable[E, Any],
) -> None
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.dispatch"></a>

### dispatch `async`

```python
dispatch[E: Eventable](event_state: EventState[E]) -> None
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.prepare"></a>

### prepare

```python
prepare[E: Eventable](event_state: EventState[E]) -> None
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.enqueue"></a>

### enqueue

```python
enqueue[E: Eventable](state: EventState[E]) -> None
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.process"></a>

### process `async`

```python
process(envelope: Any) -> None
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.deliver"></a>

### deliver `async`

```python
deliver(event_id: UUID, *, raise_errors: bool = False) -> None
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.get"></a>

### get `async`

```python
get[E: Eventable](event_type: type[E]) -> AsyncIterator[EventState[E]]
```

```python
get[E: Eventable](event: E) -> EventState[E] | None
```

```python
get(*events: *ETs) -> EventStatesGroup[*ETs,]
```

```python
get(*items: Any) -> Any
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.retract"></a>

### retract `async`

```python
retract[E: Eventable](state: EventState[E]) -> bool
```

<a id="fastsprout.events.backend.in_memory.InMemoryBroker.stop"></a>

### stop `async`

```python
stop() -> None
```

<a id="fastsprout.events.backend.async_queue.__all__"></a>

## \_\_all\_\_ `module-attribute`

```python
__all__ = ['AsyncQueueBroker']
```

<a id="fastsprout.events.backend.async_queue.AsyncQueueBroker"></a>

## AsyncQueueBroker

Bases: `InMemoryBroker`

Schedule concurrent event delivery through a local asyncio queue.

<a id="fastsprout.events.backend.async_queue.AsyncQueueBroker.queue"></a>

### queue `instance-attribute`

```python
queue: Queue[UUID] = asyncio.Queue[UUID]() if queue is None else queue
```

<a id="fastsprout.events.backend.async_queue.AsyncQueueBroker.consumer"></a>

### consumer `instance-attribute`

```python
consumer: Task[None] | None = None
```

<a id="fastsprout.events.backend.async_queue.AsyncQueueBroker.__init__"></a>

### \_\_init\_\_

```python
__init__(queue: Queue[UUID] | None = None) -> None
```

<a id="fastsprout.events.backend.async_queue.AsyncQueueBroker.dispatch"></a>

### dispatch `async`

```python
dispatch[E: Eventable](event_state: EventState[E]) -> None
```

<a id="fastsprout.events.backend.async_queue.AsyncQueueBroker.consume"></a>

### consume `async`

```python
consume() -> None
```

<a id="fastsprout.events.backend.async_queue.AsyncQueueBroker.complete"></a>

### complete

```python
complete(event_id: UUID, _: Task[None]) -> None
```

<a id="fastsprout.events.backend.async_queue.AsyncQueueBroker.stop"></a>

### stop `async`

```python
stop() -> None
```

<a id="fastsprout.events.backend.nats.__all__"></a>

## \_\_all\_\_ `module-attribute`

```python
__all__ = ['NATSBroker']
```

<a id="fastsprout.events.backend.nats.NATSBroker"></a>

## NATSBroker

Bases: `TransportBroker`

<a id="fastsprout.events.backend.nats.NATSBroker.native"></a>

### native `instance-attribute`

```python
native = native
```

<a id="fastsprout.events.backend.nats.NATSBroker.route"></a>

### route `instance-attribute`

```python
route = route
```

<a id="fastsprout.events.backend.nats.NATSBroker.subscription"></a>

### subscription `instance-attribute`

```python
subscription = subscription
```

<a id="fastsprout.events.backend.nats.NATSBroker.__init__"></a>

### \_\_init\_\_

```python
__init__(
    native: NatsBroker,
    *,
    route: Callable[[type[Eventable]], str] = event_route,
    subscription: Callable[
        [type[Event], Callable[[EventMessage], Awaitable[None]]],
        Callable[[], Awaitable[None]],
    ]
    | None = None,
) -> None
```

<a id="fastsprout.events.backend.nats.NATSBroker.connect"></a>

### connect `async`

```python
connect() -> None
```

<a id="fastsprout.events.backend.nats.NATSBroker.register"></a>

### register

```python
register(
    event_type: type[Event], handler: Callable[[EventMessage], Awaitable[None]]
) -> Callable[[], Awaitable[None]]
```

<a id="fastsprout.events.backend.nats.NATSBroker.send"></a>

### send `async`

```python
send(message: EventMessage, event_type: type[Eventable]) -> None
```

<a id="fastsprout.events.backend.nats.NATSBroker.stop"></a>

### stop `async`

```python
stop() -> None
```

<a id="fastsprout.events.backend.kafka.__all__"></a>

## \_\_all\_\_ `module-attribute`

```python
__all__ = ['KafkaBroker']
```

<a id="fastsprout.events.backend.kafka.KafkaBroker"></a>

## KafkaBroker

Bases: `TransportBroker`

<a id="fastsprout.events.backend.kafka.KafkaBroker.native"></a>

### native `instance-attribute`

```python
native = native
```

<a id="fastsprout.events.backend.kafka.KafkaBroker.route"></a>

### route `instance-attribute`

```python
route = route
```

<a id="fastsprout.events.backend.kafka.KafkaBroker.group_id"></a>

### group\_id `instance-attribute`

```python
group_id = group_id
```

<a id="fastsprout.events.backend.kafka.KafkaBroker.subscription"></a>

### subscription `instance-attribute`

```python
subscription = subscription
```

<a id="fastsprout.events.backend.kafka.KafkaBroker.__init__"></a>

### \_\_init\_\_

```python
__init__(
    native: KafkaBroker,
    *,
    route: Callable[[type[Eventable]], str] = event_route,
    group_id: str | None = "fastsprout",
    subscription: Callable[
        [type[Event], Callable[[EventMessage], Awaitable[None]]],
        Callable[[], Awaitable[None]],
    ]
    | None = None,
) -> None
```

<a id="fastsprout.events.backend.kafka.KafkaBroker.connect"></a>

### connect `async`

```python
connect() -> None
```

<a id="fastsprout.events.backend.kafka.KafkaBroker.register"></a>

### register

```python
register(
    event_type: type[Event], handler: Callable[[EventMessage], Awaitable[None]]
) -> Callable[[], Awaitable[None]]
```

<a id="fastsprout.events.backend.kafka.KafkaBroker.send"></a>

### send `async`

```python
send(message: EventMessage, event_type: type[Eventable]) -> None
```

<a id="fastsprout.events.backend.kafka.KafkaBroker.stop"></a>

### stop `async`

```python
stop() -> None
```
