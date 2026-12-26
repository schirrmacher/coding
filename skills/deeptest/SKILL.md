---
name: deeptest
description: Audit tests by reading them as documentation and challenging whether each one has a clear purpose, a name that reflects it, and an API-level focus. Targets test suites by default, or a specific file/class chosen by the user. Detects vague names, low-level setup noise, over-mocking, and tests that fail to show how the API is meant to be used.
triggers:
  - phrase: "/deeptest"
  - phrase: "review the tests"
  - phrase: "audit the tests"
  - phrase: "simplify the tests"
  - phrase: "challenge the tests"
---

# Deep Test

Audit tests as documentation for someone encountering the API for the first time.

## Context

- Use `/deeptest <folder|file|class>` to select a target
- Accept `/deeptest <target> --scope unit|integration|all` to select a layer
- Default to tests of public APIs unless the user narrows or changes scope
- Handle "review the tests", "audit the tests", or "simplify the tests"
- Use the same audit for "challenge the tests"

Examples of narrower requests include "audit the tests for OrderProcessor"
and "review tests in cache.spec.ts".

## Audit Protocol

- Check every scoped test for a single observable behavior and reason to fail
- Read setup, action, and assertions in the order a caller would encounter them
- Judge whether a reader could learn correct API usage from the test
- Flag every failure of purpose, naming, abstraction, clarity, or state visibility
- Cite the concrete test by file and name for every finding

## Report template

Return the structured audit directly in the conversation.

<example>

```
## Deep Test: <target>

### Tests (<scope>)
<table of every test in scope with name and the API surface it exercises>

### Purpose Analysis
<per-test: what behavior is being verified and whether the name reflects it>

### Findings
<numbered list of vague names, low-level noise, over-mocking, duplication, and documentation gaps>

### Recommendations
<table: action | before | after | why>
```

</example>

## Your task

### 1. Inventory tests

- Scan the target for every test in scope
- Record the name, file, entry point, and setup shape
- Group tests by shared interface

### 2. Map each test to the API

- Identify the public method or endpoint
- Record inputs and the asserted outcome
- Distinguish domain assertions from implementation details
- Compare how tests of the same subject express intent

### 3. Challenge purpose and naming

- Look for unrelated assertions that give a test multiple reasons to fail
- Prefer behavior names like `rejects_orders_with_expired_coupon` over `test_submit`
- Verify the body proves the name's claim without surprise assertions
- Flag unclear purposes and duplicates hidden behind different inputs

### 4. Check the abstraction level

- Compare setup and actions with real callers and flag artificial fixtures
- Look for private state access, patched internals, and field assignments
- Check that mocks replace network, clock, or DB boundaries, never the subject
- Flag assertions about internal call logs or order instead of observable results

### 5. Trace state transitions

- Check stores, caches, state machines, aggregates, and long-lived services
- Check setup uses real actions like `deposit` or `register` to uphold invariants
- Spell out actions in order so the reader can replay them
- Focus on one transition per test so failures identify the broken action
- Flag hidden actions or outcomes using the checks below

| State | Evidence |
|---|---|
| Before | Establish and assert the starting state through a public query |
| After | Assert the new state through the API without private field or database inspection |
| Illegal transition | Show the rejected action's outcome and verify the state stayed unchanged |

### 6. Check clarity

- Flag setup noise that a factory, builder, or fixture could hide
- Check whether values like `42`, `"foo"`, or `true` need domain names
- Flag API calls buried between setup and assertions
- Flag piles of field checks that obscure the contract
- Flag scrolling, helper jumps, or clever DSLs that obscure given/when/then

Examples of domain names include `EXPIRED_COUPON` and `ADMIN_USER`.

### 7. Challenge coverage across the suite

- Find public operations without tests demonstrating intended use
- Check errors, boundaries, and edge cases at the happy path's interface level
- Identify redundant cases covering one branch with trivial input differences
- Check whether each behavior belongs at unit, integration, or contract level
- Propose specific merges, deletions, renames, or additions

### 8. Report the audit

- Tabulate every test with its subject and intent
- Give each purpose one line and assess how well the name matches
- Number each finding and give its severity and category
- Use purpose, naming, abstraction, clarity, or coverage as categories
- Tabulate recommendations with action, before, after, and why

## Examples

**Input**: `/deeptest src/orders`

**Output**:

<example>

```
## Deep Test: src/orders

### Tests (public API)

| Test                                        | Subject             | Intent                              |
|---------------------------------------------|---------------------|-------------------------------------|
| test_submit_1                               | OrderService.submit | unclear, multiple assertions       |
| test_submit_works                           | OrderService.submit | happy path, name says nothing       |
| it_charges_customer_and_reserves_stock      | OrderService.submit | combined behavior, two reasons      |
| rejects_submit_when_cart_is_empty           | OrderService.submit | empty cart guard                    |
| test_internal_validate_called_once          | OrderService.submit | asserts internal call, not outcome  |

### Purpose Analysis

- test_submit_1 / test_submit_works: names hide the behavior; bodies
  assert a mix of totals, stock, and notifications
- it_charges_customer_and_reserves_stock: two behaviors in one test,
  a failure will not tell you which contract broke
- rejects_submit_when_cart_is_empty: clear name, single assertion
- test_internal_validate_called_once: verifies private collaboration,
  would break on any refactor that preserves behavior

### Findings

1. **Naming**: test_submit_1, test_submit_works give no signal about
   the behavior under test; a failing CI log tells the reader nothing
2. **Purpose**: it_charges_customer_and_reserves_stock bundles two
   independent outcomes; split so each failure has one cause
3. **Abstraction**: test_internal_validate_called_once reaches into
   the implementation; replace with an outcome-based assertion on the
   public result
4. **Clarity**: every submit test rebuilds Order and Customer inline
   with 8+ fields; extract an anOrder() builder so the body shows
   only what is specific to each case
5. **Coverage**: no test demonstrates submit with an expired coupon,
   a documented supported input

### Recommendations

| Action  | Before                                         | After                                              | Why                                           |
|---------|------------------------------------------------|----------------------------------------------------|-----------------------------------------------|
| Rename  | test_submit_1, test_submit_works               | submits_order_and_returns_confirmation             | Name states the behavior verified             |
| Split   | it_charges_customer_and_reserves_stock         | charges_customer_on_submit + reserves_stock_on_submit | One reason to fail per test                |
| Replace | test_internal_validate_called_once             | rejects_submit_with_invalid_line_item              | Assert outcome, not internal call             |
| Extract | Inline Order/Customer construction in 5 tests  | anOrder().withItems(...).build() fixture           | Hide setup, highlight what differs per test   |
| Add     | (no coverage)                                  | applies_discount_when_coupon_is_valid + rejects_expired_coupon | Cover documented behavior    |
```

</example>

**Input**: `/deeptest lib/cache.spec.ts`

**Output**:

<example>

```
## Deep Test: lib/cache.spec.ts

### Tests (unit)

| Test                                      | Subject                 | Intent                              |
|-------------------------------------------|-------------------------|-------------------------------------|
| cache get returns value                   | Cache.get               | round-trip get/set                  |
| cache set works                           | Cache.set               | duplicate of above                  |
| ttl expires                               | Cache.get after ttl     | expiry behavior                     |
| should call internal _evict on overflow   | Cache internals         | asserts private method call         |
| test getOrSet                             | Cache.getOrSet          | unclear intent                      |

### Purpose Analysis

- cache get returns value / cache set works: both assert the same
  round-trip; one is enough
- ttl expires: clear intent but uses sleep(1100), flaky and slow
- should call internal _evict on overflow: verifies private behavior
  instead of the observable effect (oldest entry gone)
- test getOrSet: name reveals nothing about when to use getOrSet

### Findings

1. **Purpose**: cache get returns value and cache set works verify
   the same behavior with different phrasing; merge
2. **Naming**: test getOrSet does not tell the reader what the
   method guarantees; the test is supposed to be the docs for it
3. **Abstraction**: should call internal _evict on overflow couples
   the test to implementation; the user-visible contract is "oldest
   entry is evicted when capacity is exceeded"
4. **Clarity**: ttl expires uses a real sleep; inject a clock to
   make the test fast, deterministic, and self-documenting about
   how ttl is measured
5. **Coverage**: no test demonstrates getOrSet's cache-aside
   contract (compute on miss, return cached on hit)

### Recommendations

| Action  | Before                                       | After                                                           | Why                                           |
|---------|----------------------------------------------|-----------------------------------------------------------------|-----------------------------------------------|
| Merge   | cache get returns value + cache set works    | returns_value_previously_set                                    | Single round-trip behavior, one test          |
| Rename  | test getOrSet                                | computes_value_on_miss + returns_cached_value_on_hit            | Names document the cache-aside contract       |
| Replace | should call internal _evict on overflow      | evicts_oldest_entry_when_capacity_exceeded                      | Assert the observable effect, not the call    |
| Refactor| ttl expires using real sleep(1100)           | expires_entry_after_ttl_elapses using injected clock            | Deterministic, fast, names the seam           |
| Add     | (no coverage)                                | returns_null_for_unknown_key + overwrites_existing_value        | Document the remaining public contract        |
```

</example>

**Input**: `/deeptest src/account` (stateful subject: `Account` aggregate)

**Output**:

<example>

```
## Deep Test: src/account

### Tests (behavior)

| Test                                       | Subject             | Intent                              |
|--------------------------------------------|---------------------|-------------------------------------|
| test_balance                               | Account             | unclear, inspects private field    |
| deposit_and_withdraw                       | Account             | two actions, balance only at end    |
| overdraft_throws                           | Account.withdraw    | rejection, no state check after     |
| test_close                                 | Account.close       | closes but does not verify frozen   |

### Purpose Analysis

- test_balance: sets account._balance = 100 directly, then reads
  account.balance; the transition is never exercised through the API
- deposit_and_withdraw: performs two actions and asserts the final
  balance only; a reader cannot tell which action produced which
  effect, and a regression in deposit could be masked by withdraw
- overdraft_throws: asserts the exception but does not verify that
  the balance is unchanged afterwards, because a silent corruption would
  still pass
- test_close: calls close() but never attempts a follow-up action
  to prove the account actually rejects further operations

### Findings

1. **State visibility**: test_balance bypasses the API by writing
   to _balance directly; the test proves nothing about deposit
2. **Actions visible**: deposit_and_withdraw collapses two
   transitions into one assertion; split so each action's effect
   on balance is shown
3. **Before/after**: overdraft_throws asserts the error but not
   that balance is preserved; the invariant is the whole point
4. **Setup uses API**: tests that need a funded account construct
   it by field assignment instead of calling deposit(), bypassing
   invariants the real code relies on
5. **Illegal transitions**: test_close does not verify that
   deposit/withdraw on a closed account are rejected and leave
   state untouched

### Recommendations

| Action   | Before                                                 | After                                                                                         | Why                                              |
|----------|--------------------------------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------|
| Replace  | test_balance (writes _balance directly)                | deposit_increases_balance: given empty, deposit(100), assert balance == 100                   | Exercise the transition through the public API   |
| Split    | deposit_and_withdraw                                   | deposit_increases_balance + withdraw_decreases_balance                                        | One action per test, each transition visible     |
| Extend   | overdraft_throws                                       | rejects_withdraw_exceeding_balance_and_leaves_balance_unchanged                               | Assert both the rejection and state preservation |
| Refactor | Tests setting _balance directly                        | anAccount().funded(100) builder that calls deposit()                                          | Starting state built through real actions        |
| Add      | (no coverage)                                          | rejects_deposit_on_closed_account + rejects_withdraw_on_closed_account                        | Cover illegal transitions and state invariance   |
```

</example>
