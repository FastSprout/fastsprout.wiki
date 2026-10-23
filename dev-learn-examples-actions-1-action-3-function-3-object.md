<a id="3-object"></a>

# 3. Object

Action — function with typed custom object.

<a id="source"></a>

## Source

```python
"""Action — function with typed custom object."""

import asyncio
from typing import assert_type

from fastsprout.actions import action
from fastsprout.core import Field, typed_fields


@typed_fields
class HeroIn:
    name: Field[str]

    def __init__(self, name: str) -> None:
        self.name = name

    def __repr__(self) -> str:
        return f'HeroIn(name="{self.name}")'


@typed_fields
class HeroOut:
    name: Field[str]

    def __init__(self, name: str) -> None:
        self.name = name

    def __repr__(self) -> str:
        return f'HeroOut(name="{self.name}")'


@action
async def create_hero(payload: HeroIn) -> HeroOut:
    return HeroOut(name=payload.name)


async def main() -> None:
    hero = await create_hero(HeroIn(name="Batman"))

    assert_type(hero, HeroOut)
    print("HeroOut:", hero)


if __name__ == "__main__":
    asyncio.run(main())
```

<a id="result"></a>

## Result

```text
HeroOut: HeroOut(name="Batman")
```
