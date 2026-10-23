<a id="sql-api"></a>

# SQL API

<a id="fastsprout.data.backend.sql.SQLEntity"></a>

## SQLEntity

Bases: `SQLModel`, `Schema`, `HasOrm[Mapped[Any]]`, `BaseSQLEntity[IDT]`, `Generic[IDT, SourceT]`

SQL entity with an optional signpost type checked on declaration.

<a id="fastsprout.data.backend.sql.SQLEntity.__table__"></a>

### \_\_table\_\_ `class-attribute`

```python
__table__: Table
```

<a id="fastsprout.data.backend.sql.SQLEntity.id"></a>

### id `instance-attribute`

```python
id: ReadField[IDT]
```

<a id="fastsprout.data.backend.sql.SQLEntity.__sql_entity__"></a>

### \_\_sql\_entity\_\_ `classmethod`

```python
__sql_entity__() -> type[Self]
```

<a id="fastsprout.data.backend.sql.SQLEntity.__sql_source__"></a>

### \_\_sql\_source\_\_ `classmethod`

```python
__sql_source__() -> type[SourceT]
```

Expose the source type for inference without constructing a source.

<a id="fastsprout.data.backend.sql.SQLEntity.__init_subclass__"></a>

### \_\_init\_subclass\_\_

```python
__init_subclass__() -> None
```

<a id="fastsprout.data.backend.sql.SQLEntityStream"></a>

## SQLEntityStream

Bases: `SimpleAsyncEntityStream[E]`, `AsyncEntityStreamable[E]`, `SQLDataBackend`

Entity stream backed by a SQLAlchemy `Select`.

Operations that SQL can express are pushed down into the statement
(take → LIMIT, drop → OFFSET, sort by field → ORDER BY, distinct,
count, first, column projection via to\_values). Everything else
(Python predicates/mappers) falls back to the in-memory stream over
a server-side cursor — rows are never fully buffered.

<a id="fastsprout.data.backend.sql.SQLEntityStream.query"></a>

### query `instance-attribute`

```python
query: BaseQuery[E, Select[tuple[E]]] | None = None
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.statement"></a>

### statement `instance-attribute`

```python
statement = stmt
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.__init__"></a>

### \_\_init\_\_

```python
__init__(
    stmt: Select[tuple[E]] | BaseQuery[E, Select[tuple[E]]],
    signpost: SQLSignpost
    | Signpostable[AbstractAsyncContextManager[AsyncSession]],
) -> None
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.clone"></a>

### clone

```python
clone(stmt: Select[tuple[E]]) -> SQLEntityStream[E]
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.__aiter__"></a>

### \_\_aiter\_\_

```python
__aiter__() -> AsyncIterator[E]
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.join"></a>

### join

```python
join[F: Entitieable, Key: Hashable, LeftOrm, RightOrm](
    other: AsyncEntityStreamable[F],
    *,
    on: tuple[FieldRef[E, Key, LeftOrm], FieldRef[F, Key, RightOrm]],
) -> JoinedStream[E, F]
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.take"></a>

### take

```python
take(n: int) -> SimpleAsyncEntityStream[E]
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.drop"></a>

### drop

```python
drop(n: int) -> SimpleAsyncEntityStream[E]
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.distinct"></a>

### distinct

```python
distinct() -> SimpleAsyncEntityStream[E]
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.filter"></a>

### filter

```python
filter(predicate: PredicateCallable[E]) -> SimpleAsyncEntityStream[E]
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.sort"></a>

### sort

```python
sort[R: RichComparisonable[Any]](
    key: GetterCallable[E, R], reverse: bool = False
) -> AsyncEntityStreamable[E]
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.count"></a>

### count `async`

```python
count() -> int
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.first"></a>

### first `async`

```python
first() -> E | None
```

<a id="fastsprout.data.backend.sql.SQLEntityStream.to_values"></a>

### to\_values

```python
to_values[K: HashableAndValuable](
    mapper: MapperCallable[E, K],
) -> AsyncValueStreamable[K]
```

<a id="fastsprout.data.backend.sql.SQLQuery"></a>

## SQLQuery

Bases: `BaseQuery[E, Select[tuple[E]]]`, `Generic[E, SourceT]`

Infer the entity's source; source= additionally pins its instance.

<a id="fastsprout.data.backend.sql.SQLQuery.source"></a>

### source `class-attribute` `instance-attribute`

```python
source: SourceT | None = source
```

<a id="fastsprout.data.backend.sql.SQLQuery.native_conditions"></a>

### native\_conditions `property`

```python
native_conditions: bool
```

<a id="fastsprout.data.backend.sql.SQLQuery.__init__"></a>

### \_\_init\_\_

```python
__init__(
    entity: SQLEntityClassable[E, SourceT],
    statement: Select[tuple[E]] | None = None,
    limit_value: int | UndefinedType | None = Undefined,
    offset_value: Annotated[int, Ge(0)] = 0,
    conditions: tuple[Expression[E], ...] = (),
    orderings: tuple[tuple[str, bool], ...] = (),
    source: SourceT | None = None,
) -> None
```

<a id="fastsprout.data.backend.sql.SQLQuery.build"></a>

### build

```python
build() -> Select[tuple[E]]
```

<a id="fastsprout.data.backend.sql.SQLQuery.join"></a>

### join

```python
join[F: SQLEntity[Any], L: SQLEntity[Any], Key: Hashable, LO, RO](
    entity: type[SQLEntity[Any, SourceT]],
    condition: FieldComparison[L, F, Key, LO, RO],
) -> SQLJoinedQuery[SourceT, FieldPredicate[F], E, F]
```

<a id="fastsprout.data.backend.sql.SQLValueStream"></a>

## SQLValueStream

Bases: `SimpleAsyncValueStream[T]`, `AsyncValueStreamable[T]`, `SQLDataBackend`

Single-column stream backed by a SQLAlchemy `Select`.

Pushes down take/drop/distinct/sort and the aggregate terminals
(count, sum, min, max) into SQL; Python callables fall back to the
in-memory stream over a server-side cursor.

<a id="fastsprout.data.backend.sql.SQLValueStream.statement"></a>

### statement `instance-attribute`

```python
statement = stmt
```

<a id="fastsprout.data.backend.sql.SQLValueStream.__init__"></a>

### \_\_init\_\_

```python
__init__(
    stmt: Select[tuple[T]],
    signpost: SQLSignpost
    | Signpostable[AbstractAsyncContextManager[AsyncSession]],
) -> None
```

<a id="fastsprout.data.backend.sql.SQLValueStream.clone"></a>

### clone

```python
clone(stmt: Select[tuple[T]]) -> SQLValueStream[T]
```

<a id="fastsprout.data.backend.sql.SQLValueStream.__aiter__"></a>

### \_\_aiter\_\_

```python
__aiter__() -> AsyncIterator[T]
```

<a id="fastsprout.data.backend.sql.SQLValueStream.aggregate"></a>

### aggregate `async`

```python
aggregate(fn: Any) -> Any
```

<a id="fastsprout.data.backend.sql.SQLValueStream.take"></a>

### take

```python
take(n: int) -> SQLValueStream[T]
```

<a id="fastsprout.data.backend.sql.SQLValueStream.drop"></a>

### drop

```python
drop(n: int) -> SQLValueStream[T]
```

<a id="fastsprout.data.backend.sql.SQLValueStream.distinct"></a>

### distinct

```python
distinct() -> SQLValueStream[T]
```

<a id="fastsprout.data.backend.sql.SQLValueStream.sort"></a>

### sort

```python
sort[R: RichComparisonable](
    key: GetterCallable[T, R] | None = None, reverse: bool = False
) -> AsyncValueStreamable[T]
```

<a id="fastsprout.data.backend.sql.SQLValueStream.count"></a>

### count `async`

```python
count() -> int
```

<a id="fastsprout.data.backend.sql.SQLValueStream.first"></a>

### first `async`

```python
first() -> T | None
```

<a id="fastsprout.data.backend.sql.SQLValueStream.sum"></a>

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

<a id="fastsprout.data.backend.sql.SQLValueStream.min"></a>

### min `async`

```python
min[K: RichComparisonable](
    key: GetterCallable[T, K] | None = None,
) -> T | None
```

<a id="fastsprout.data.backend.sql.SQLValueStream.max"></a>

### max `async`

```python
max[K: RichComparisonable](
    key: GetterCallable[T, K] | None = None,
) -> T | None
```
