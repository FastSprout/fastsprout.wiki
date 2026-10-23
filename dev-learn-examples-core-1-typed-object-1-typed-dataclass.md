<a id="1-typed-dataclass"></a>

# 1. Typed Dataclass

@typed\_dataclass — stdlib @dataclass + Field[T] descriptors.

Same Field[T] declaration ergonomics as BaseSchema, no Pydantic overhead,
no runtime validation. Useful for internal value objects.

<a id="source"></a>

## Source

```python
"""@typed_dataclass — stdlib @dataclass + Field[T] descriptors.

Same Field[T] declaration ergonomics as BaseSchema, no Pydantic overhead,
no runtime validation. Useful for internal value objects.
"""

from fastsprout.core.decorators import typed_dataclass
from fastsprout.core.fields import Field


@typed_dataclass
class Point:
    x: Field[int]
    y: Field[int]
    label: Field[str]


def main() -> None:
    p = Point(x=1, y=2, label="origin-ish")

    print(p)
    print(Point.x)


if __name__ == "__main__":
    main()
```

<a id="result"></a>

## Result

```text
Point(x=1, y=2, label='origin-ish')
<Point.x>
```
