---
name: test-writing
description: Use when writing, planning, or reviewing tests — unit tests, integration
  tests, adding test coverage
---

# Test Writing

## Core principles

1. **Tests are a bug-catching tool.** A test's job is to catch bugs easily. It asserts
   **what should happen** and **what must not happen** — the expected outcome and the
   things that must never occur (rejections, missing side effects, phantom data).

2. **Tests follow business logic, not code.** Write every test from the business rule the
   behavior must satisfy — independent of the implementation. If the code deviates from
   the business logic, the test fails. A test derived from the code can never disagree
   with it, so it can never catch a bug in that code.

3. **Anticipate what might cause a bug.** For each behavior, think about the likely failure
   points — edge cases, contract boundaries, integration seams — and write tests that would
   fail if a plausible bug were introduced. A test earns its place if introducing a
   realistic bug turns it red.

4. **Model the real contract of external dependencies.** Before mocking, capture the real
   contract (argument shape and order, validation strictness, error behavior) from source,
   docs, or observed behavior — never from your own calling code. A mock must reject what
   the real thing rejects.

## How to write a unit test — verify each block (one function)

- Think of the system as blocks. A unit test verifies **one block's logic** in isolation,
  with no I/O.
- Derive assertions from the business rule that block implements: given inputs → correct
  outputs.
- Assert **both** the expected behavior **and** what must not happen (invalid inputs
  rejected, no unintended effects).
- Cover the happy path, edge cases, validation rejections, and error branches.
- Replace external dependencies with **contract-faithful doubles**; assert the exact call
  arguments (shape and order) and the returned result.

## How to write an integration test — assemble the blocks, one black box

- Unit tests already verified each block, so **assume every block is correct** — like Lego,
  combine blocks known to be good.
- **Combine the blocks and verify they work together** as one assembled system.
- The assembly is **one black box**: feed inputs at its boundary, assert outputs at its
  boundary. **Internals are never tested** here.
- Define the boundary's expected behavior from **business logic**: assert what should happen
  end-to-end **and** what must not happen.
- Stub **only external** boundaries (network, wallet, third-party services); our own blocks
  run for real inside the box.
- Drive through public inputs (UI clicks/typing, HTTP requests) and assert public outputs
  (rendered state, responses, observable side effects).
- Cover the **failure paths** through the assembly, not just success.

## Checklist

- [ ] Real contract of each external dependency verified (and where)?
- [ ] Mocks reject what the real things reject?
- [ ] Tests written from **business logic**, independent of the implementation?
- [ ] Both **expected behavior** and **must-not-happen** cases asserted?
- [ ] Likely bug causes anticipated — would a realistic bug turn this test red?
- [ ] Unit tests verify each block's logic, including edge and error branches?
- [ ] Integration test assembles the verified blocks as one black box — internals untested?
- [ ] Only external boundaries stubbed — our own code runs for real?
- [ ] Tests written in the same change as the code?

## Don'ts

- Writing tests to match the code instead of the business logic.
- A mock that ignores arguments or returns canned values.
- Asserting a guessed call shape as "expected".
- Testing only what happens, never what must not happen.
- An integration test that re-tests block internals or stubs our own blocks.
- Mocking a third-party API before capturing its real contract.
