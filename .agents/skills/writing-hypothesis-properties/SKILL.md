---
name: writing-hypothesis-properties
description: Generates clean, mutation-ready Python property-based tests (PBTs) using Hypothesis for target Python modules. Use when writing, generating, or reviewing Hypothesis `@given` properties, invariants, or PBT suites intended for human-in-the-loop review and Mithridates (`mith`) verification.
---

# Writing Hypothesis Properties

Generate high-signal, non-vacuous Python property-based tests (PBTs) using Hypothesis that are easy for a human reviewer to approve or reject and easy for `mith` to analyze and mutate.

## Core Principles

1. **Test intent, not the implementation.** Derive properties from docstrings, type signatures, domain invariants, and contracts. Do not mechanically mirror internal branches of the target function—that rubber-stamps existing bugs.
2. **Prefer constructive strategies over filtering.** Build valid inputs directly with `st.*` strategies (e.g., `st.integers(min_value=1)`, `st.lists(..., min_size=1)`) instead of rejecting bad inputs with `assume()`.
3. **Keep assertions explicit and top-level.** Write direct `assert` statements inside each `@given` test function so AST mutation tools can inspect, negate, and strengthen them reliably.
4. **Design for human-in-the-loop (HITL) triage.** Every generated suite must end with a concise summary explaining what each property guarantees and any assumptions the reviewer should verify.

## Workflow

### 1. Inspect the Target Module
Read the target Python file (`<target>.py`) and identify:
- Public functions and their input/output types.
- Preconditions and valid input domains (from types, docstrings, validation errors).
- Postconditions, invariants, and relationships between inputs and outputs.
- Edge cases (empty collections, zero, negative numbers, duplicates, boundaries, `None`).

Flag any ambiguous behavior or suspected bug as an **assumption for human review** instead of baking it silently into a property.

### 2. Select High-Value Property Archetypes
Choose distinct, complementary properties per target function rather than repeating weak checks. See [references/property-patterns.md](references/property-patterns.md) for templates covering:
- Round-trip / inverse
- Idempotence
- Invariant preservation (length, multiset, ordering, bounds)
- Algebraic laws (commutativity, associativity, identity)
- Metamorphic relations
- Differential / simple reference model
- Precondition / exception contracts

Aim for 2–5 focused, meaningful properties per function. Do not pad the suite with trivial type checks.

### 3. Write Hypothesis Tests (`test_<module>.py`)
Follow these structural rules for compatibility with `mith`:
- Use `@given(...)` decorators directly on test functions named `test_<target>_<property>`.
- Use explicit `assert` statements in the test body (no hidden assertions buried inside shared helper functions).
- Pair each test file clearly with its single target module (e.g., `test_intervals.py` targeting `intervals.py`).
- Keep each property focused on one logical invariant (or tightly related conjuncts) so redundancy and mutation failures are easy to diagnose.
- Use `pytest.raises(...)` explicitly for invalid-input contract tests.

```python
from hypothesis import given, strategies as st
from my_module import normalize_range

@given(st.integers(), st.integers())
def test_normalize_range_ordered(a: int, b: int) -> None:
    lo, hi = normalize_range(a, b)
    assert lo <= hi
    assert {lo, hi} == {a, b}
```

### 4. Self-Check Against Anti-Patterns
Before finishing, audit every generated property against [references/anti-patterns.md](references/anti-patterns.md):
- No tautologies (`assert f(x) == f(x)` or re-implementing `f`).
- No vacuous tests (over-filtering `assume()`, impossible `if` guards guarding assertions).
- No trivially weak assertions (`isinstance(res, object)`, `len(res) >= 0`).
- No hidden assertions inside indirect helper calls.
- No redundant duplicate properties that check the exact same invariant in weaker form.

### 5. Run Verification (if available)
If the test suite can be executed in the environment:
1. Run `pytest <test_file>` to verify properties pass on the unmodified target.
2. If `mith` is installed, run `mith check <test_file> --target <target_file>` to surface vacuity, strengthening, and SUT-mutation findings.

If a property fails on the unmodified target, do **not** weaken the property to make it pass—report whether the property assumption is wrong or the target code may have a bug.

### 6. Output a HITL Review Summary
End your response with a concise table for the human reviewer:

| Property | Target | Claimed Invariant | Assumptions / Notes |
| --- | --- | --- | --- |
| `test_foo_round_trip` | `foo` | `decode(encode(x)) == x` | Assumes valid UTF-8 strings |

Call out:
- Any domain assumptions that could be wrong.
- Any target functions that were skipped (e.g., I/O, external state, nondeterminism).
- Any edge cases worth manual review.
