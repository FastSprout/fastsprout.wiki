<a id="core-api"></a>

# Core API

<a id="runtime-dto-derivation"></a>

## Runtime DTO derivation

For an entity `User`, derive read, write, or combined DTO classes:

```python
from fastsprout.core import (
    derive_read_dto,
    derive_read_write_dto,
    derive_write_dto,
)

UserRead = derive_read_dto(User)
UserCreate = derive_write_dto(User)
UserUpdate = derive_read_write_dto(User)
```

Each function reuses its class for the same entity. Visibility is enforced
at runtime; type checkers see `type[User]`. For static field restrictions,
declare `class UserRead(ReadDTO, User): ...` instead.

<a id="fastsprout.core.typed_pyd_dataclass"></a>

## typed\_pyd\_dataclass `module-attribute`

```python
typed_pyd_dataclass = typed_pydantic_dataclass
```

<a id="fastsprout.core.inject_depends"></a>

## inject\_depends `module-attribute`

```python
inject_depends: DependencyInjector = DependencyInjector()
```

<a id="fastsprout.core.Undefined"></a>

## Undefined `module-attribute`

```python
Undefined: Final[UndefinedType] = UndefinedType()
```

<a id="fastsprout.core.__all__"></a>

## \_\_all\_\_ `module-attribute`

```python
__all__ = [
    "ActionGroupable",
    "Actionable",
    "BaseFastSproutError",
    "BaseSchema",
    "Chunk",
    "Context",
    "DependencyInjector",
    "Depends",
    "EntityVisibility",
    "ExtraReadDTO",
    "ExtraReadField",
    "ExtraReadWriteDTO",
    "ExtraWriteDTO",
    "ExtraWriteField",
    "FastSproutError",
    "Field",
    "IDType",
    "IdentificatorType",
    "InternalField",
    "PublicIDType",
    "ReadDTO",
    "ReadField",
    "ReadWriteDTO",
    "Schema",
    "TriggerActionable",
    "Undefined",
    "UndefinedType",
    "WriteDTO",
    "WriteField",
    "dataclass",
    "derive_read_dto",
    "derive_read_write_dto",
    "derive_write_dto",
    "dto",
    "hidden_lazy_await",
    "inject_depends",
    "lazy_await",
    "typed_dataclass",
    "typed_fields",
    "typed_pyd_dataclass",
]
```

<a id="fastsprout.core.IdentificatorType"></a>

## IdentificatorType

```python
IdentificatorType = IdentificatableType
```

<a id="fastsprout.core.IDType"></a>

## IDType

```python
IDType = IdentificatableType
```

<a id="fastsprout.core.PublicIDType"></a>

## PublicIDType

```python
PublicIDType = IdentificatableType
```

<a id="fastsprout.core.Actionable"></a>

## Actionable

Bases: `Protocol`

Atomic unit of work in fastsprout.

Actions take a single typed payload and return a typed result.
Exposed through channels (REST, CLI, task, event) via decorators
from interface layers.

<a id="fastsprout.core.Actionable.__call__"></a>

### \_\_call\_\_ `async`

```python
__call__(payload: I) -> O
```

<a id="fastsprout.core.ActionGroupable"></a>

## ActionGroupable

Bases: `Protocol`

Group of actions — class with multiple decorated methods.

<a id="fastsprout.core.ActionGroupable.__action_group__"></a>

### \_\_action\_group\_\_ `class-attribute`

```python
__action_group__: bool
```

<a id="fastsprout.core.TriggerActionable"></a>

## TriggerActionable

Bases: `Protocol`

Action triggered without payload (cron jobs, no-input commands).

<a id="fastsprout.core.TriggerActionable.__call__"></a>

### \_\_call\_\_ `async`

```python
__call__() -> O
```

<a id="fastsprout.core.DependencyInjector"></a>

## DependencyInjector

Resolve Depends providers with per-call caching and callable overrides.

<a id="fastsprout.core.DependencyInjector.dependency_providers"></a>

### dependency\_providers `instance-attribute`

```python
dependency_providers: dict[Callable[..., Any], Callable[..., Any]] = {}
```

<a id="fastsprout.core.DependencyInjector.dependency_overrides"></a>

### dependency\_overrides `instance-attribute`

```python
dependency_overrides: dict[Callable[..., Any], Callable[..., Any]] = {}
```

<a id="fastsprout.core.DependencyInjector.__init__"></a>

### \_\_init\_\_

```python
__init__() -> None
```

<a id="fastsprout.core.DependencyInjector.marker"></a>

### marker `staticmethod`

```python
marker(parameter: Parameter, annotation: Any) -> tuple[Any, Any]
```

<a id="fastsprout.core.DependencyInjector.provider"></a>

### provider

```python
provider(marker: Any, annotation: Any) -> Callable[..., Any]
```

<a id="fastsprout.core.DependencyInjector.dependency_key"></a>

### dependency\_key

```python
dependency_key[**P, R](
    provider: Callable[P, R], active: frozenset[int] = frozenset()
) -> UUID | None
```

<a id="fastsprout.core.DependencyInjector.call_sync"></a>

### call\_sync `staticmethod`

```python
call_sync(provider: Callable[..., Any], bound: BoundArguments) -> Any
```

<a id="fastsprout.core.DependencyInjector.call_async"></a>

### call\_async `async` `staticmethod`

```python
call_async(provider: Callable[..., Any], bound: BoundArguments) -> Any
```

<a id="fastsprout.core.DependencyInjector.arguments"></a>

### arguments

```python
arguments(
    function: Callable[..., Any],
    args: tuple[Any, ...],
    kwargs: dict[str, Any],
    supplied: BoundArguments | None = None,
) -> tuple[inspect.BoundArguments, list[tuple[str, Any, Any]]]
```

<a id="fastsprout.core.DependencyInjector.bind"></a>

### bind

```python
bind(bound: BoundArguments, supplied: BoundArguments | None) -> None
```

<a id="fastsprout.core.DependencyInjector.resolve_dependency"></a>

### resolve\_dependency

```python
resolve_dependency(
    marker: Any,
    annotation: Any,
    cache: dict[object, Any],
    active: set[Callable[..., Any]],
) -> Any
```

<a id="fastsprout.core.DependencyInjector.aresolve_dependency"></a>

### aresolve\_dependency `async`

```python
aresolve_dependency(
    marker: Any,
    annotation: Any,
    cache: dict[object, Any],
    active: set[Callable[..., Any]],
    supplied: BoundArguments | None = None,
) -> Any
```

<a id="fastsprout.core.DependencyInjector.resolve"></a>

### resolve

```python
resolve(marker: Any, annotation: Any) -> Any
```

<a id="fastsprout.core.DependencyInjector.aresolve"></a>

### aresolve `async`

```python
aresolve(marker: Any, annotation: Any) -> Any
```

<a id="fastsprout.core.DependencyInjector.inject"></a>

### inject

```python
inject(
    function: Callable[..., Any], args: tuple[Any, ...], kwargs: dict[str, Any]
) -> inspect.BoundArguments
```

<a id="fastsprout.core.DependencyInjector.ainject"></a>

### ainject `async`

```python
ainject(
    function: Callable[..., Any],
    args: tuple[Any, ...],
    kwargs: dict[str, Any],
    extra_dependencies: Sequence[DependsClass] = (),
    supplied: BoundArguments | None = None,
) -> inspect.BoundArguments
```

<a id="fastsprout.core.DependencyInjector.__call__"></a>

### \_\_call\_\_

```python
__call__[**P, R](function: Callable[P, R]) -> Callable[P, R]
```

<a id="fastsprout.core.ExtraReadDTO"></a>

## ExtraReadDTO

Bases: `DTO`

Read fields including explicitly requested extra read fields.

<a id="fastsprout.core.ExtraReadDTO.__fastsprout_operations__"></a>

### \_\_fastsprout\_operations\_\_ `class-attribute`

```python
__fastsprout_operations__: frozenset[str] = frozenset({'read', 'extra_read'})
```

<a id="fastsprout.core.ExtraReadDTO.fastsprout_visibility"></a>

### fastsprout\_visibility `property`

```python
fastsprout_visibility: Literal['extra_read']
```

<a id="fastsprout.core.ExtraReadWriteDTO"></a>

## ExtraReadWriteDTO

Bases: `DTO`

Read and write fields including both kinds of extra fields.

<a id="fastsprout.core.ExtraReadWriteDTO.__fastsprout_operations__"></a>

### \_\_fastsprout\_operations\_\_ `class-attribute`

```python
__fastsprout_operations__: frozenset[str] = frozenset(
    {"read", "write", "extra_read", "extra_write"}
)
```

<a id="fastsprout.core.ExtraReadWriteDTO.fastsprout_visibility"></a>

### fastsprout\_visibility `property`

```python
fastsprout_visibility: Literal['extra_read_write']
```

<a id="fastsprout.core.ExtraWriteDTO"></a>

## ExtraWriteDTO

Bases: `DTO`

Write fields including explicitly requested extra write fields.

<a id="fastsprout.core.ExtraWriteDTO.__fastsprout_operations__"></a>

### \_\_fastsprout\_operations\_\_ `class-attribute`

```python
__fastsprout_operations__: frozenset[str] = frozenset({"write", "extra_write"})
```

<a id="fastsprout.core.ExtraWriteDTO.fastsprout_visibility"></a>

### fastsprout\_visibility `property`

```python
fastsprout_visibility: Literal['extra_write']
```

<a id="fastsprout.core.ReadDTO"></a>

## ReadDTO

Bases: `DTO`

Use first in the bases of a read DTO, followed by the source entity.

<a id="fastsprout.core.ReadDTO.__fastsprout_operations__"></a>

### \_\_fastsprout\_operations\_\_ `class-attribute`

```python
__fastsprout_operations__: frozenset[str] = frozenset({'read'})
```

<a id="fastsprout.core.ReadDTO.fastsprout_visibility"></a>

### fastsprout\_visibility `property`

```python
fastsprout_visibility: Literal['read']
```

<a id="fastsprout.core.ReadWriteDTO"></a>

## ReadWriteDTO

Bases: `DTO`

Union of read and write fields; internal fields are still forbidden.

<a id="fastsprout.core.ReadWriteDTO.__fastsprout_operations__"></a>

### \_\_fastsprout\_operations\_\_ `class-attribute`

```python
__fastsprout_operations__: frozenset[str] = frozenset({'read', 'write'})
```

<a id="fastsprout.core.ReadWriteDTO.fastsprout_visibility"></a>

### fastsprout\_visibility `property`

```python
fastsprout_visibility: Literal['read_write']
```

<a id="fastsprout.core.WriteDTO"></a>

## WriteDTO

Bases: `DTO`

Use first in the bases of a write DTO, followed by the source entity.

<a id="fastsprout.core.WriteDTO.__fastsprout_operations__"></a>

### \_\_fastsprout\_operations\_\_ `class-attribute`

```python
__fastsprout_operations__: frozenset[str] = frozenset({'write'})
```

<a id="fastsprout.core.WriteDTO.fastsprout_visibility"></a>

### fastsprout\_visibility `property`

```python
fastsprout_visibility: Literal['write']
```

<a id="fastsprout.core.BaseFastSproutError"></a>

## BaseFastSproutError

Bases: `Exception`

Base for all fastsprout exceptions.

<a id="fastsprout.core.FastSproutError"></a>

## FastSproutError

Bases: `BaseFastSproutError`

Fastsprout exceptions.

<a id="fastsprout.core.EntityVisibility"></a>

## EntityVisibility

Unrestricted source; DTO bases supply a concrete visibility mode.

Only this private marker is Any. Field value types remain fully typed.
The open marker allows a DTO to narrow visibility without an incompatible
override of a literal-valued member on its source entity.

<a id="fastsprout.core.EntityVisibility.fastsprout_visibility"></a>

### fastsprout\_visibility `property`

```python
fastsprout_visibility: Any
```

<a id="fastsprout.core.ExtraReadField"></a>

## ExtraReadField

Bases: `Field[T, ExtraReadable]`

Excluded from ordinary DTOs; requires extended read visibility.

<a id="fastsprout.core.ExtraReadField.__fastsprout_ops__"></a>

### \_\_fastsprout\_ops\_\_ `class-attribute`

```python
__fastsprout_ops__: frozenset[str] = frozenset({'extra_read'})
```

<a id="fastsprout.core.ExtraWriteField"></a>

## ExtraWriteField

Bases: `Field[T, ExtraWritable]`

Excluded from ordinary DTOs; requires extended write visibility.

<a id="fastsprout.core.ExtraWriteField.__fastsprout_ops__"></a>

### \_\_fastsprout\_ops\_\_ `class-attribute`

```python
__fastsprout_ops__: frozenset[str] = frozenset({'extra_write'})
```

<a id="fastsprout.core.Field"></a>

## Field

Bases: `Generic[T, FieldOwner, FieldOrm]`

Typed field descriptor.

Annotation form: `is_active: Field[bool]`

Behavior

* On class: `Hero.is_active` → FieldRef[Hero, bool, OrmCtor]
  (carries entity binding for repository.select; the SQLAlchemy
  overload types `.orm` as `Mapped[T]`)
* On instance: `hero.is_active` → bool (the value)

Defaults are declared through the specifier, not raw assignment —
this keeps both the type checker and the runtime model build happy:

```text
class Hero(BaseSchema):
    age: Field[int] = Field(default=0)
    uid: Field[UUID] = Field(default_factory=uuid4)
```

Use `.set(value)` for partial-update assignment objects:
Hero.is\_active.set(True) # FieldAssignment[bool]

<a id="fastsprout.core.Field.__slots__"></a>

### \_\_slots\_\_ `class-attribute` `instance-attribute`

```python
__slots__ = ('default', 'default_factory', 'name', 'orm')
```

<a id="fastsprout.core.Field.__fastsprout_ops__"></a>

### \_\_fastsprout\_ops\_\_ `class-attribute`

```python
__fastsprout_ops__: frozenset[str] = frozenset({'read', 'write'})
```

<a id="fastsprout.core.Field.name"></a>

### name `instance-attribute`

```python
name: str = ''
```

<a id="fastsprout.core.Field.orm"></a>

### orm `instance-attribute`

```python
orm: FieldOrm | None = None
```

<a id="fastsprout.core.Field.default"></a>

### default `instance-attribute`

```python
default: T | UndefinedType = default
```

<a id="fastsprout.core.Field.default_factory"></a>

### default\_factory `instance-attribute`

```python
default_factory: Callable[[], T] | None = default_factory
```

<a id="fastsprout.core.Field.__init__"></a>

### \_\_init\_\_

```python
__init__(
    *,
    default: T | UndefinedType = Undefined,
    default_factory: Callable[[], T] | None = None,
) -> None
```

<a id="fastsprout.core.Field.descriptor"></a>

### descriptor `classmethod`

```python
descriptor(name: str, orm: FieldOrm | None = None) -> Self
```

Internal: build the descriptor installed on model classes.

Bypasses the public specifier constructor — framework use only
(metaclasses), never part of the user-facing API.

<a id="fastsprout.core.Field.__set_name__"></a>

### \_\_set\_name\_\_

```python
__set_name__(owner: type, name: str) -> None
```

<a id="fastsprout.core.Field.set"></a>

### set

```python
set(value: T) -> FieldAssignment[T]
```

<a id="fastsprout.core.Field.__get__"></a>

### \_\_get\_\_

```python
__get__[E: SQLExtraReadable](
    instance: None, owner: type[E]
) -> FieldRef[E, T, Mapped[T]]
```

```python
__get__[E: SQLExtraWritable](
    instance: None, owner: type[E]
) -> FieldRef[E, T, Mapped[T]]
```

```python
__get__[E: SQLReadable](
    instance: None, owner: type[E]
) -> FieldRef[E, T, Mapped[T]]
```

```python
__get__[E: SQLWritable](
    instance: None, owner: type[E]
) -> FieldRef[E, T, Mapped[T]]
```

```python
__get__[E: SQLInternalable](
    instance: None, owner: type[E]
) -> FieldRef[E, T, Mapped[T]]
```

```python
__get__[E: SQLFieldable](
    instance: None, owner: type[E]
) -> FieldRef[E, T, Mapped[T]]
```

```python
__get__[E: Readable](
    instance: None, owner: type[E]
) -> FieldRef[E, T, FieldOrm | None]
```

```python
__get__[OrmCtor](
    instance: None, owner: type[HasOrm[OrmCtor]]
) -> FieldRef[Any, T, OrmCtor]
```

```python
__get__[E](instance: None, owner: type[E]) -> FieldRef[E, T, FieldOrm | None]
```

```python
__get__(
    instance: None, owner: type[FieldOwner]
) -> FieldRef[FieldOwner, T, FieldOrm | None]
```

```python
__get__(instance: FieldOwner, owner: type[FieldOwner]) -> T
```

```python
__get__(instance: object | None, owner: type) -> FieldRef[Any, T, Any] | T
```

<a id="fastsprout.core.Field.default_value"></a>

### default\_value

```python
default_value(owner_name: str) -> T
```

<a id="fastsprout.core.Field.check_visibility"></a>

### check\_visibility

```python
check_visibility(owner: type) -> None
```

<a id="fastsprout.core.Field.__set__"></a>

### \_\_set\_\_

```python
__set__(instance: FieldOwner, value: T) -> None
```

<a id="fastsprout.core.Field.__repr__"></a>

### \_\_repr\_\_

```python
__repr__() -> str
```

<a id="fastsprout.core.InternalField"></a>

## InternalField

Bases: `Field[T, Internalable]`

Accessible on the entity, excluded from every public DTO.

<a id="fastsprout.core.InternalField.__fastsprout_ops__"></a>

### \_\_fastsprout\_ops\_\_ `class-attribute`

```python
__fastsprout_ops__: frozenset[str] = frozenset({'internal'})
```

<a id="fastsprout.core.ReadField"></a>

## ReadField

Bases: `Field[T, Readable]`

Included in read DTOs, excluded from write-only DTOs.

<a id="fastsprout.core.ReadField.__fastsprout_ops__"></a>

### \_\_fastsprout\_ops\_\_ `class-attribute`

```python
__fastsprout_ops__: frozenset[str] = frozenset({'read'})
```

<a id="fastsprout.core.WriteField"></a>

## WriteField

Bases: `Field[T, Writable]`

Included in write DTOs, excluded from read-only DTOs.

<a id="fastsprout.core.WriteField.__fastsprout_ops__"></a>

### \_\_fastsprout\_ops\_\_ `class-attribute`

```python
__fastsprout_ops__: frozenset[str] = frozenset({'write'})
```

<a id="fastsprout.core.BaseSchema"></a>

## BaseSchema

Bases: `Schema`, `EntityVisibility`, `BaseModel`

Base schema with type-safe field descriptors.

Subclasses declare fields with Field[T] annotations:

```text
class Hero(BaseSchema):
    id: Field[UUID]
    is_active: Field[bool]
    name: Field[str]
```

Then

hero = Hero(id=uuid(), is\_active=True, name="SuperMan")
hero.is\_active # bool
Hero.is\_active # Field[bool]
Hero.is\_active.set(True) # FieldAssignment[bool]

<a id="fastsprout.core.BaseSchema.model_config"></a>

### model\_config `class-attribute`

```python
model_config: ConfigDict = ConfigDict(
    alias_generator=AliasGenerator(
        alias=to_snake, validation_alias=to_camel, serialization_alias=to_camel
    ),
    populate_by_name=True,
)
```

<a id="fastsprout.core.Schema"></a>

## Schema

Declare a FastSprout schema without requiring runtime validation.

<a id="fastsprout.core.Schema.__slots__"></a>

### \_\_slots\_\_ `class-attribute` `instance-attribute`

```python
__slots__ = ()
```

<a id="fastsprout.core.Chunk"></a>

## Chunk

Bases: `AsyncIterable[T]`

A lazy input batch that dependencies may replace.

<a id="fastsprout.core.Chunk.source"></a>

### source `instance-attribute`

```python
source: AnyIterable[T] = source
```

<a id="fastsprout.core.Chunk.__init__"></a>

### \_\_init\_\_

```python
__init__(source: AnyIterable[T]) -> None
```

<a id="fastsprout.core.Chunk.__aiter__"></a>

### \_\_aiter\_\_

```python
__aiter__() -> AsyncIterator[T]
```

<a id="fastsprout.core.UndefinedType"></a>

## UndefinedType

Sentinel type for 'no value provided'.

fastsprout's own `PydanticUndefined`: a single shared singleton,
falsy, safe to copy/pickle, usable anywhere a missing value must be
distinguished from `None` (which is a real value).

<a id="fastsprout.core.UndefinedType.__slots__"></a>

### \_\_slots\_\_ `class-attribute` `instance-attribute`

```python
__slots__ = ()
```

<a id="fastsprout.core.UndefinedType.__bool__"></a>

### \_\_bool\_\_

```python
__bool__() -> bool
```

<a id="fastsprout.core.UndefinedType.__copy__"></a>

### \_\_copy\_\_

```python
__copy__() -> UndefinedType
```

<a id="fastsprout.core.UndefinedType.__deepcopy__"></a>

### \_\_deepcopy\_\_

```python
__deepcopy__(memo: dict[int, Any]) -> UndefinedType
```

<a id="fastsprout.core.UndefinedType.__reduce__"></a>

### \_\_reduce\_\_

```python
__reduce__() -> str
```

<a id="fastsprout.core.UndefinedType.__repr__"></a>

### \_\_repr\_\_

```python
__repr__() -> str
```

<a id="fastsprout.core.Context"></a>

## Context

```python
Context(provider: Callable[..., Schema] | None = None) -> Any
```

Request a typed value from the current invocation or its provider.

<a id="fastsprout.core.hidden_lazy_await"></a>

## hidden\_lazy\_await

```python
hidden_lazy_await[**P, R](method: Callable[P, Awaitable[R]]) -> Callable[P, R]
```

```python
hidden_lazy_await[**P, R](method: Callable[P, R]) -> Callable[P, R]
```

```python
hidden_lazy_await[**P, R](
    method: Callable[P, Awaitable[R] | R],
) -> Callable[P, R]
```

<a id="fastsprout.core.typed_dataclass"></a>

## typed\_dataclass

```python
typed_dataclass[C](
    cls: type[C], *, frozen: bool = False, kw_only: bool = False
) -> type[C]
```

```python
typed_dataclass[C](
    cls: None = None, *, frozen: bool = False, kw_only: bool = False
) -> Callable[[type[C]], type[C]]
```

```python
typed_dataclass[C](
    cls: type[C] | None = None, *, frozen: bool = False, kw_only: bool = False
) -> type[C] | Callable[[type[C]], type[C]]
```

Apply stdlib @dataclass + install Field[T] descriptors.

Auto-generated **init**, **repr**, **eq**. No runtime validation.

Example

@typed\_dataclass
class User:
field\_int: Field[int]
field\_str: Field[str]

<a id="fastsprout.core.Depends"></a>

## Depends

```python
Depends(
    dependency: Callable[..., Any] | None = None, *, use_cache: bool = True
) -> Any
```

<a id="fastsprout.core.derive_read_dto"></a>

## derive\_read\_dto

```python
derive_read_dto[E](entity: type[E]) -> type[E]
```

Derive a DTO exposing fields marked for reading.

<a id="fastsprout.core.derive_read_write_dto"></a>

## derive\_read\_write\_dto

```python
derive_read_write_dto[E](entity: type[E]) -> type[E]
```

Derive a DTO exposing read and write fields, excluding internal fields.

<a id="fastsprout.core.derive_write_dto"></a>

## derive\_write\_dto

```python
derive_write_dto[E](entity: type[E]) -> type[E]
```

Derive a DTO exposing fields marked for writing.

<a id="fastsprout.core.dataclass"></a>

## dataclass

```python
typed_dataclass[C](
    cls: type[C], *, frozen: bool = False, kw_only: bool = False
) -> type[C]
```

```python
typed_dataclass[C](
    cls: None = None, *, frozen: bool = False, kw_only: bool = False
) -> Callable[[type[C]], type[C]]
```

```python
dataclass[C](
    cls: type[C] | None = None, *, frozen: bool = False, kw_only: bool = False
) -> type[C] | Callable[[type[C]], type[C]]
```

Apply stdlib @dataclass + install Field[T] descriptors.

Auto-generated **init**, **repr**, **eq**. No runtime validation.

Example

@typed\_dataclass
class User:
field\_int: Field[int]
field\_str: Field[str]
