---
name: tidb-review-skill
description: Code review guidance for TiDB changes that add or modify scalar builtin functions, with focus on keeping vectorized counterparts in sync, performance considerations, and ensuring effective vectorized tests are added or updated.
---

# TiDB Review Skill

## Overview

Review TiDB changes (especially under `pkg/expression/`) that add or modify scalar builtin functions. Prioritize vectorized parity and vectorized test coverage.

## Workflow

1. Identify scalar builtin changes (new/modified `builtin_*.go`, signatures, or behavior changes).
2. Locate vectorized counterparts (`*_vec.go`, `*_vec_generated.go`) and confirm the same semantic changes are applied.
3. Validate or request vectorized tests that exercise the updated logic effectively.

## Review Checklist

- **Vectorized parity**: If scalar behavior changes, ensure corresponding `vecEval*` logic changes too. If `vectorized()` should be true, verify it is true and uses the updated code path.
- **Same bug, same fix**: When fixing a bug in scalar evaluation, check whether the vectorized path has the same issue and needs the same fix.
- **Full variant coverage**: Make sure all related function variants/signatures are handled (avoid missing a variant in vectorized code or tests).
- **Behavioral equivalence**: Row-based `eval*` and `vecEval*` must match for nulls, warnings, overflow/truncation, collation/timezone, and error types.
- **Test deduplication**: If multiple tests are identical in structure, consolidate into a table-driven or shared helper instead of duplicating.

## Vectorized Testing (Effective Approach)

- Prefer existing vectorized test frameworks in `pkg/expression/`:
  - `testVectorizedBuiltinFunc` / `testVectorizedEvalOneVec` in `pkg/expression/bench_test.go`
  - `TestVectorizedBuiltin*` in `*_vec_test.go` and `*_vec_generated_test.go`
- Add cases to existing vec test tables instead of introducing new files where possible.
- Ensure tests compare `vecEval*` vs row-based `eval*` per-row, including null bitmap and warning count checks.
- Use chunks with size > 1 and include nulls; for non-deterministic functions, assert invariants rather than strict equality.
- If vectorized is intentionally unsupported, call it out explicitly in the review and ensure tests reflect it.

## Vectorized Performance Review

- **Batch-first evaluation**: Avoid per-row `eval*` in `vecEval*` loops; use column slices and operate on the batch.
- **Minimize allocations**: Ensure `result.ResizeXXX`/`ReserveXXX` is called once and reuse buffers; avoid per-row `Append*`.
- **Avoid Datum conversions**: Prefer typed accessors (e.g. `Int64s()`, `Float64s()`, `Decimals()`) over `GetDatum`.
- **Null handling cost**: Short-circuit for all-null inputs and use `result.SetNull(i, true)` only when needed; avoid repeated `IsNull` checks if nulls are known.
- **Selection vector aware**: When `sel` is present, iterate on `sel` and avoid work on filtered-out rows.
- **Type-specific fast paths**: Keep hot paths on the common type/size; avoid reflective or interface-heavy calls inside loops.
- **Warnings/errors**: Preserve warning behavior without per-row overhead where possible; aggregate when safe.

## References

- `references/zanmato1984-review-notes.md` for example review comments and patterns to emulate.
