<a id="2-dataclass"></a>

# 2. Dataclass

Create a hero with a class action and typed dataclasses.
The same action API works without Pydantic models.

<a id="source"></a>

## Source

```python
"""Create a hero with a class action and typed dataclasses.
The same action API works without Pydantic models."""

import asyncio
from typing import assert_type

from fastsprout.actions import Action
from fastsprout.core import Field, Schema, typed_dataclass


@typed_dataclass
class HeroIn(Schema):
    name: Field[str]


@typed_dataclass
class HeroOut(Schema):
    name: Field[str]


class CreateHero(Action[HeroIn, HeroOut]):
    async def __call__(self, payload: HeroIn) -> HeroOut:
        return HeroOut(name=payload.name)


async def main() -> None:
    hero = await CreateHero()(HeroIn(name="Batman"))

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
