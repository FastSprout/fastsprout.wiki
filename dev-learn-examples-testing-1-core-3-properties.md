<a id="3-properties"></a>

# 3. Properties

Run typed Hypothesis properties through pytest.

<a id="source"></a>

## Source

```python
"""Run typed Hypothesis properties through pytest."""

from fastsprout.testing.core.properties import given, strategies


@given(strategies.integers(), strategies.integers())
def test_addition_is_commutative(x: int, y: int) -> None:
    assert x + y == y + x
```

<a id="result"></a>

## Result

```text
examples/testing/01_core/03_properties.py::test_addition_is_commutative PASSED [100%]
```
