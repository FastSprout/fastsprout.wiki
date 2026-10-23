<a id="data-api"></a>

# Data API

<a id="fastsprout.data.DataR"></a>

## DataR

Bases: `Routerable`

<a id="fastsprout.data.DataR.dependencies"></a>

### dependencies `class-attribute` `instance-attribute`

```python
dependencies: Sequence[DependsClass] = ()
```

<a id="fastsprout.data.DataR.bindings"></a>

### bindings `instance-attribute`

```python
bindings: Bindinger | None = None
```

<a id="fastsprout.data.DataR.bus"></a>

### bus `instance-attribute`

```python
bus: EventBus | None = bus
```

<a id="fastsprout.data.DataR.__init_bindings__"></a>

### \_\_init\_bindings\_\_ `property`

```python
__init_bindings__: Bindinger
```

<a id="fastsprout.data.DataR.__init__"></a>

### \_\_init\_\_

```python
__init__(
    *,
    bus: EventBus | None = None,
    dependencies: Sequence[DependsClass] | None = None,
) -> None
```

<a id="fastsprout.data.DataR.__aenter__"></a>

### \_\_aenter\_\_ `async`

```python
__aenter__() -> Self
```

<a id="fastsprout.data.DataR.__aexit__"></a>

### \_\_aexit\_\_ `async`

```python
__aexit__(
    exc_type: type[BaseException] | None,
    exc_value: BaseException | None,
    traceback: TracebackType | None,
) -> None
```

<a id="fastsprout.data.DataR.ability"></a>

### ability

```python
ability[E: Entitieable](
    entity: type[E],
) -> DataAbilitable[E, Any, BaseQuery[E, Any], Finalizable]
```

<a id="fastsprout.data.DataR.stream"></a>

### stream

```python
stream[E: Entitieable, ContextT, *Ts](
    q: JoinedQueryable[E, ContextT, *Ts],
) -> AsyncJoinedStreamable[*Ts,]
```

```python
stream[E: Entitieable, StatementT](
    q: BaseQuery[E, StatementT],
) -> AsyncEntityStreamable[E]
```

```python
stream[E: Entitieable, StatementT, ContextT, *Ts](
    q: BaseQuery[E, StatementT] | JoinedQueryable[E, ContextT, *Ts],
) -> AsyncEntityStreamable[E] | AsyncJoinedStreamable[*Ts,]
```

<a id="fastsprout.data.DataR.join"></a>

### join

```python
join[E: Entitieable, StatementT](q: BaseQuery[E, StatementT]) -> RoutedJoin[E]
```

Start a lazy inner join; consume it inside this DataR context.

<a id="fastsprout.data.DataR.finalize"></a>

### finalize `async`

```python
finalize() -> None
```

Flush staged intents, then finalize bound backends —
highest `priority` first.

<a id="fastsprout.data.DataR.abort"></a>

### abort `async`

```python
abort() -> None
```

Drop staged intents and abort bound backends.

<a id="fastsprout.data.JoinedStream"></a>

## JoinedStream

Bases: `AsyncJoinedStreamable[*Ts,]`

Lazy inner joins producing flat, statically typed tuples.

Each step buffers its right source in a hash index, then streams the
left rows in order. Duplicate keys produce every matching pair in
right-source order. Keys must be hashable; None is an ordinary key.
Plans are immutable, but replay requires replayable input sources.
Routed sources must share one active DataR context; this is checked
during iteration, including sources wrapped in stream transformations.

<a id="fastsprout.data.JoinedStream.iterate"></a>

### iterate `instance-attribute`

```python
iterate: Callable[[], AsyncGenerator[tuple[*Ts,], None]] = rows
```

<a id="fastsprout.data.JoinedStream.__init__"></a>

### \_\_init\_\_

```python
__init__[T](first: AsyncIterable[T]) -> None
```

<a id="fastsprout.data.JoinedStream.from_factory"></a>

### from\_factory `staticmethod`

```python
from_factory[*Rs](
    factory: Callable[[], AsyncGenerator[tuple[*Rs,], None]],
) -> JoinedStream[*Rs,]
```

<a id="fastsprout.data.JoinedStream.join"></a>

### join

```python
join[T](
    stream: AsyncIterable[T], *, on: tuple[JoinKey[tuple[*Ts,]], JoinKey[T]]
) -> JoinedStream[*Ts, T]
```

Append a source, matching keys from the accumulated row and item.

Both key functions can be synchronous or asynchronous, following
the same callback conventions as the other data streams.

<a id="fastsprout.data.JoinedStream.__aiter__"></a>

### \_\_aiter\_\_

```python
__aiter__() -> AsyncGenerator[tuple[*Ts,], None]
```

Return an iterator; close it explicitly when stopping early.

<a id="fastsprout.data.JoinedStream.to_list"></a>

### to\_list `async`

```python
to_list() -> list[tuple[*Ts,]]
```

<a id="fastsprout.data.SimpleAsyncEntityStream"></a>

## SimpleAsyncEntityStream

Bases: `BaseCommonStream[E]`, `AsyncEntityStreamable[E]`

<a id="fastsprout.data.SimpleAsyncEntityStream.join"></a>

### join

```python
join[F: Entitieable, Key: Hashable, LeftOrm, RightOrm](
    other: AsyncEntityStreamable[F],
    *,
    on: tuple[FieldRef[E, Key, LeftOrm], FieldRef[F, Key, RightOrm]],
) -> JoinedStream[E, F]
```

<a id="fastsprout.data.SimpleAsyncEntityStream.concat"></a>

### concat `async`

```python
concat(*others: AsyncEntityStreamable[E] | AnyIterable[E])
```

<a id="fastsprout.data.SimpleAsyncEntityStream.map"></a>

### map `async`

```python
map[R: Entitieable](mapper: MapperCallable[E, R])
```

<a id="fastsprout.data.SimpleAsyncEntityStream.sort"></a>

### sort `async`

```python
sort[R: RichComparisonable[Any]](
    key: GetterCallable[E, R], reverse: bool = False
)
```

<a id="fastsprout.data.SimpleAsyncEntityStream.filter"></a>

### filter `async`

```python
filter(predicate: PredicateCallable[E])
```

<a id="fastsprout.data.SimpleAsyncEntityStream.only_of"></a>

### only\_of `async`

```python
only_of[R: Entitieable](entity: type[R])
```

<a id="fastsprout.data.SimpleAsyncEntityStream.distinct"></a>

### distinct `async`

```python
distinct()
```

<a id="fastsprout.data.SimpleAsyncEntityStream.peek"></a>

### peek `async`

```python
peek(consumer: ConsumerCallable[E])
```

<a id="fastsprout.data.SimpleAsyncEntityStream.take"></a>

### take `async`

```python
take(n: int)
```

<a id="fastsprout.data.SimpleAsyncEntityStream.drop"></a>

### drop `async`

```python
drop(n: int)
```

<a id="fastsprout.data.SimpleAsyncEntityStream.take_while"></a>

### take\_while `async`

```python
take_while(predicate: PredicateCallable[E])
```

<a id="fastsprout.data.SimpleAsyncEntityStream.drop_while"></a>

### drop\_while `async`

```python
drop_while(predicate: PredicateCallable[E])
```

<a id="fastsprout.data.SimpleAsyncEntityStream.to_values"></a>

### to\_values `async`

```python
to_values[K: HashableAndValuable](mapper: MapperCallable[E, K])
```

<a id="fastsprout.data.SimpleAsyncValueStream"></a>

## SimpleAsyncValueStream

Bases: `BaseCommonStream[T]`, `AsyncValueStreamable[T]`

<a id="fastsprout.data.SimpleAsyncValueStream.concat"></a>

### concat `async`

```python
concat(*others: AsyncValueStreamable[T] | AnyIterable[T])
```

<a id="fastsprout.data.SimpleAsyncValueStream.map"></a>

### map `async`

```python
map[R: Valuable](mapper: MapperCallable[T, R])
```

<a id="fastsprout.data.SimpleAsyncValueStream.filter"></a>

### filter `async`

```python
filter(predicate: PredicateCallable[T])
```

<a id="fastsprout.data.SimpleAsyncValueStream.distinct"></a>

### distinct `async`

```python
distinct()
```

<a id="fastsprout.data.SimpleAsyncValueStream.peek"></a>

### peek `async`

```python
peek(consumer: ConsumerCallable[T])
```

<a id="fastsprout.data.SimpleAsyncValueStream.take"></a>

### take `async`

```python
take(n: int)
```

<a id="fastsprout.data.SimpleAsyncValueStream.drop"></a>

### drop `async`

```python
drop(n: int)
```

<a id="fastsprout.data.SimpleAsyncValueStream.take_while"></a>

### take\_while `async`

```python
take_while(predicate: PredicateCallable[T])
```

<a id="fastsprout.data.SimpleAsyncValueStream.drop_while"></a>

### drop\_while `async`

```python
drop_while(predicate: PredicateCallable[T])
```

<a id="fastsprout.data.SimpleAsyncValueStream.sort"></a>

### sort `async`

```python
sort[R: RichComparisonable](
    key: GetterCallable[T, R] | None = None, reverse: bool = False
)
```

<a id="fastsprout.data.SimpleAsyncValueStream.sum"></a>

### sum `async`

```python
sum[Item]() -> T | tuple[Item, ...] | None
```

```python
sum[R: Valuable]() -> T | R | None
```

```python
sum() -> Valuable | None
```

<a id="fastsprout.data.Relationship"></a>

## Relationship

```python
Relationship() -> Any
```

Declare an entity relation; SQL entities derive its foreign key.
