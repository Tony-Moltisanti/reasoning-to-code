# Lesson 4 — Decision-Making and Evaluating Solutions

## Learning objective
Compare solutions based on whether they solve the real problem and what consequences they may introduce.

## 1. Evaluate options systematically
Ask:
1. Does the option solve the actual problem?
2. Does it address the underlying cause?
3. Could it introduce another problem?
4. Is it practical within available constraints?
5. Can we verify that it works?

The easiest option is not necessarily the best option.

## 2. Workaround versus durable correction
A workaround reduces or avoids a symptom, often temporarily. A durable correction addresses the underlying problem.

Example: If a grade formula is wrong, manually correcting one student's grade is a workaround. Correcting the formula and checking affected records addresses the underlying issue more fully.

A workaround can be useful when immediate risk needs to be reduced, but it should not be mistaken for a permanent fix.

## 3. Unintended consequences
A solution can remove one defect while creating another.

Example: Disabling a payment button permanently after the first click might prevent duplicate submissions, but it could also prevent a customer from retrying when the first request fails. The design must prevent duplicate transactions while still supporting safe retries.

## 4. Implementation and verification
Implementing a change is an action. Verification is the process of gathering evidence that the change produces the intended result. Consider normal cases, failure cases, boundary conditions and related behaviour.

## Examples
- Clinic booking: checking availability only when a slot is displayed may not be enough; check again at confirmation because another patient may book it in the meantime.
- Payment: a retry should not accidentally create a second charge.
- School grades: correcting the calculation formula is more durable than manually changing individual results, but affected records and input formats still need review.

## Common mistakes
- Choosing the quickest option without evaluating consequences.
- Treating a workaround as a permanent correction.
- Fixing a symptom while leaving the cause intact.
- Declaring success immediately after implementation.

## Knowledge-check practice
1. Why is a warning telling customers not to retry a payment weaker than making repeated requests safe?
2. Why should a proposed solution be checked for unintended consequences?
3. What is the difference between implementing a correction and verifying it?

## Answer guidance
1. The warning relies on customer behaviour and does not correct the system's duplicate-processing behaviour.
2. A correction can create a new failure or block legitimate use.
3. Implementation changes the system; verification gathers evidence that the change works as intended.
