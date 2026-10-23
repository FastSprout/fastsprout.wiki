<a id="3-action-iterator"></a>

# 3. Action Iterator

IteratorActionable — async streaming (async-gen). Class and function styles.

<a id="source"></a>

## Source

```python
"""IteratorActionable — async streaming (async-gen). Class and function styles."""

import asyncio
from collections.abc import AsyncIterator

from fastsprout.core.action import IteratorActionable
from fastsprout.core.fields import Field
from fastsprout.core.schema import BaseSchema


class GreetBatchIn(BaseSchema):
    name: Field[str]
    times: Field[int]


class GreetOut(BaseSchema):
    message: Field[str]


class GreetBatch(IteratorActionable[GreetBatchIn, GreetOut]):
    async def __call__(
        self, payload: GreetBatchIn, /
    ) -> AsyncIterator[GreetOut]:
        for i in range(payload.times):
            yield GreetOut(message=f"hello, {payload.name} #{i}")


async def greet_batch(payload: GreetBatchIn, /) -> AsyncIterator[GreetOut]:
    for i in range(payload.times):
        yield GreetOut(message=f"hello, {payload.name} #{i}")


async def main() -> None:
    payload = GreetBatchIn(name="world", times=3)

    print([g.message async for g in GreetBatch()(payload)])
    print([g.message async for g in greet_batch(payload)])


if __name__ == "__main__":
    asyncio.run(main())
```

<a id="result"></a>

## Result

```text
['hello, world #0', 'hello, world #1', 'hello, world #2']
['hello, world #0', 'hello, world #1', 'hello, world #2']
```
