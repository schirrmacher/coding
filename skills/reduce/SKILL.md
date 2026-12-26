---
name: reduce
description: Deeply reduce complexity by identifying the abstract recipe underneath the code, the minimal data and state it needs, the right abstraction level for each step, and then challenging every step for necessity, overlap, and placement.
triggers:
  - phrase: "/reduce"
  - phrase: "reduce complexity"
  - phrase: "reduce this"
  - phrase: "minimize this code"
  - phrase: "challenge this code"
---

# Reduce

Challenge the necessity, data needs, overlap, and placement of each step.

## Context

- Use `/reduce <file|code-target>` or a file, snippet, or reference from context
- Look for reductions before restructuring existing code
- Handle "reduce complexity", "minimize this", or "challenge this code"

| Skill | Purpose |
|---|---|
| `/readable` | Rearrange code for clarity while preserving behavior |
| `/simplify` | Clean up the diff for reuse and efficiency |
| `/reduce` | Decide what needs to exist, in what form, and where |

## Reduction Protocol

- Complete the first four analysis steps before proposing changes
- Prefer deletion when nothing depends on a step
- Check placement first when simple code "feels" complex despite clear names
- Propose changes and wait for the user to choose what to apply

## Your task

### 1. Identify the abstract recipe

- Name the input and output in plain words
- Ignore syntax, framework, and naming
- List the minimum connecting operations in 3–7 bullets
- Treat a longer recipe as a sign of multiple responsibilities

### 2. Identify minimum data, state, and access per step

- List the required fields of each input
- Identify state that must persist across steps
- List access to databases, networks, filesystems, and globals
- Flag unused data for removal and untouched pass-throughs for relocation

### 3. Check the abstraction level

- Locate the layer where each concept has meaning
- Check whether the module owns the concept or borrows it from a neighbor
- Compare defining it at its origin with defining it at its use

### 4. Separate the steps

- Lay out each step independently to reveal dependencies
- Distinguish shared state from accidentally shared code paths
- Identify steps that can swap order without changing behavior
- Consider moving or deleting steps with no dependencies

### 5. Challenge every step in order

- Test necessity by asking what breaks upon removal
- Strip the step down to the minimum identified in step 2
- Merge or extract overlapping work, especially when 80% is identical
- Place each step with others at its level of abstraction

### 6. Propose changes

- Present a short, ordered list naming each affected step or piece of state
- Name the failed test of necessity, minimal data, overlap, or placement
- Give a concrete change and wait for the user's selection

## Output Shape

<example>

```markdown
## Recipe
1. <core step>
2. <core step>
3. <core step>

## Minimal data per step
- Step 1 needs: <fields / state / access>
- Step 2 needs: <fields / state / access>
- ...

## Misplacements
- <data/state> handled in <here> but conceptually belongs in <there> because <reason>

## Proposed reductions
1. **<Step>** fails <necessity|minimal-data|overlap|placement>. Change: <concrete>.
2. **<Step>** fails <…>. Change: <concrete>.

## Recommendation
<which 1-2 reductions to apply first and why>
```

</example>

## Example

**Input**: `/reduce src/orders/checkout.ts`

**Output**:

<example>

````markdown
## Recipe
1. Receive a cart
2. Validate the cart's items are in stock
3. Compute the total
4. Charge the customer
5. Persist an order record

## Minimal data per step
- Validate: item IDs and quantities, not prices, not customer
- Total: item prices and quantities, not stock state
- Charge: customer payment token and total, not items
- Persist: item IDs, total, customer ID, payment receipt

## Misplacements
- `taxRate` is read from cart-builder config but used only in `computeTotal`. It belongs in the pricing module.
- `validateStock` calls `inventoryService.reserve()`, which both checks AND mutates. The mutation belongs in a separate step after charge succeeds, not during validation.

## Proposed reductions
1. **Step 2 (validate)** fails *placement*. The reserve-on-validate behavior couples stock mutation to an early step. Move reservation to a new step after step 4 so a failed charge doesn't orphan reservations.
2. **Step 3 (total)** fails *minimal data*. It currently receives the full cart object. Pass only `items[]`. That removes the need for the function to know about the cart wrapper.
3. **`logCheckoutAttempt` call inside step 2** fails *necessity*. The request middleware already logs it. Delete the duplicate.
4. **`formatLineItems` and `serializeForReceipt`** fail *overlap*. Both walk the same items list and produce 80% the same fields. Merge into one `presentLineItems(items, audience)` taking an audience flag.

## Recommendation
Apply (1) first, because it is the only one with a correctness implication (orphaned reservations on failed charges). Then (4), which removes the most code. (2) and (3) are small cleanups once the bigger shape settles.
````

</example>

## Additional Focus

$ARGUMENTS
