# Property-Based Testing Anti-Patterns

Check every generated Hypothesis test against these failure modes. They cause vacuity, false confidence, or noisy mutation results in `mith`.

## 1. Vacuity via Over-Filtering (`assume`)
`assume()` discards inputs. If it filters out too many inputs, assertions barely run or never run (and Hypothesis raises `FailedHealthCheck.filter_too_much`).

```python
# BAD: rejects most generated pairs
@given(st.integers(), st.integers())
def test_bad_divide(a: int, b: int) -> None:
    assume(a > 0 and b > 0 and a % b == 0)
    assert a // b >= 1

# GOOD: construct valid inputs directly
@given(st.integers(min_value=1, max_value=10_000), st.integers(min_value=1, max_value=10_000))
def test_good_divide(q: int, b: int) -> None:
    a = q * b
    assert a // b == q
```

## 2. Guarded / Unreachable Assertions
Conditional `if` blocks that rarely trigger hide dead assertions. If negating the `assert` still passes, the property is vacuous.

```python
# BAD: assertion almost never executes
@given(st.lists(st.integers()))
def test_bad_guard(xs: list[int]) -> None:
    if len(xs) > 50 and xs == sorted(xs):
        assert binary_search(xs, xs[0]) == 0

# GOOD: generate the exact precondition directly
@given(st.lists(st.integers(), min_size=1).map(sorted))
def test_good_guard(xs: list[int]) -> None:
    assert binary_search(xs, xs[0]) >= 0
    assert xs[binary_search(xs, xs[0])] == xs[0]
```

## 3. Tautologies & Implementation Mirroring
Asserting something that is always true or repeating the implementation's exact logic catches zero bugs.

```python
# BAD: tautology
@given(st.lists(st.integers()))
def test_bad_tautology(xs: list[int]) -> None:
    assert sort_items(xs) == sort_items(xs)

# BAD: mirrors implementation verbatim (will pass even if formula is wrong)
@given(st.integers())
def test_bad_mirror(x: int) -> None:
    assert discount_price(x) == int(x * 0.9)
```

## 4. Trivially Weak Assertions
Assertions that pass on almost any broken implementation waste reviewer attention and kill few or zero SUT mutants.

```python
# BAD: checks almost nothing
@given(st.lists(st.integers()))
def test_bad_weak(xs: list[int]) -> None:
    res = sort_items(xs)
    assert isinstance(res, list)
    assert len(res) >= 0

# GOOD: asserts a real behavioral invariant
@given(st.lists(st.integers()))
def test_good_strong(xs: list[int]) -> None:
    res = sort_items(xs)
    assert len(res) == len(xs)
    assert all(res[i] <= res[i + 1] for i in range(len(res) - 1))
```

## 5. Hidden Assertions in Helpers
Burying `assert` inside generic helper functions makes property-AST mutation blind to what the property actually checks.

```python
# BAD: assertion is hidden inside a helper
@given(st.lists(st.integers()))
def test_bad_helper(xs: list[int]) -> None:
    check_sorted_invariant(sort_items(xs))

# GOOD: helper returns a bool/data, assert stays in the test body
@given(st.lists(st.integers()))
def test_good_explicit_assert(xs: list[int]) -> None:
    res = sort_items(xs)
    assert is_nondecreasing(res)
```

## 6. Redundant Properties
Writing multiple properties where one strictly subsumes another creates noise for HITL review (the weaker one kills zero unique SUT mutants). Prefer one clear, tight property over three overlapping weak ones—unless the weaker one documents a genuinely distinct contract.

## 7. Silently Weakening a Failing Property
If a generated property fails on the unmodified target code:
- Do **not** loosen `==` to `>=` or add `assume(...)` just to make it pass.
- Flag the discrepancy for the human reviewer as either a wrong assumption or a potential bug in the target.
