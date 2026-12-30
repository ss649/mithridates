# Hypothesis Property Patterns

Use these templates to produce strong, distinct, mutation-resistant properties. Adapt types and strategies to match the target function's actual domain.

## 1. Round-Trip / Inverse
For pairs of functions that serialize/deserialize, encode/decode, compress/decompress, or convert back and forth.

```python
@given(st.text())
def test_encode_decode_round_trip(value: str) -> None:
    assert decode(encode(value)) == value
```

## 2. Idempotence
Applying a normalization, canonicalization, deduplication, or sorting step twice gives the same result as once.

```python
@given(st.lists(st.integers()))
def test_normalize_idempotent(items: list[int]) -> None:
    once = normalize(items)
    twice = normalize(once)
    assert twice == once
```

## 3. Invariant Preservation
Checks properties that must always hold on the output relative to the input (bounds, ordering, length, element preservation).

```python
from collections import Counter

@given(st.lists(st.integers()))
def test_sort_preserves_elements_and_orders(items: list[int]) -> None:
    result = sort_items(items)
    assert Counter(result) == Counter(items)
    assert all(result[i] <= result[i + 1] for i in range(len(result) - 1))
```

## 4. Bounds & Clamping
For functions constraining values to a range or invariant window.

```python
@given(st.integers(), st.integers(), st.integers())
def test_clamp_within_bounds(x: int, a: int, b: int) -> None:
    lo, hi = (a, b) if a <= b else (b, a)
    result = clamp(x, lo, hi)
    assert lo <= result <= hi
    if lo <= x <= hi:
        assert result == x
```

## 5. Algebraic Laws
For mathematical, collection, or merging operations.

```python
# Commutativity
@given(st.integers(), st.integers())
def test_add_commutative(a: int, b: int) -> None:
    assert combine(a, b) == combine(b, a)

# Identity
@given(st.integers())
def test_add_identity(a: int) -> None:
    assert combine(a, 0) == a
```

## 6. Metamorphic Relations
When the exact output is hard to compute, relate outputs of transformed inputs.

```python
@given(st.lists(st.integers(), min_size=1), st.integers(min_value=-100, max_value=100))
def test_shift_shifts_max(items: list[int], delta: int) -> None:
    shifted = [x + delta for x in items]
    assert find_max(shifted) == find_max(items) + delta
```

## 7. Differential / Reference Model
Compare an optimized or complex implementation against a simple, obvious (possibly slow) reference implementation written inside the test—only when the reference is clearly simpler than the target.

```python
@given(st.lists(st.integers()))
def test_fast_dedupe_matches_reference(items: list[int]) -> None:
    reference = list(dict.fromkeys(items))
    assert fast_dedupe(items) == reference
```

## 8. Precondition / Exception Contracts
Test that explicitly invalid inputs fail with the documented exception type.

```python
import pytest

@given(st.integers(max_value=-1))
def test_factorial_rejects_negative(n: int) -> None:
    with pytest.raises(ValueError):
        factorial(n)
```
