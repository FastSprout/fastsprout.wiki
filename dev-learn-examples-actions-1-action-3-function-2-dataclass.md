<a id="2-dataclass"></a>

# 2. Dataclass

Action — function with typed dataclass object.

<a id="source"></a>

## Source

```python
"""Action — function with typed dataclass object."""

import asyncio
from typing import assert_type

from fastsprout.actions import action
from fastsprout.core import Field, typed_dataclass


@typed_dataclass
class HeroIn:
    name: Field[str]


@typed_dataclass
class HeroOut:
    name: Field[str]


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
HeroOut: HeroOut(name='Batman')
```
