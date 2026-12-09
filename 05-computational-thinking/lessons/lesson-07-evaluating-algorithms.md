# Lesson 7 — Evaluating Algorithms: Correctness, Efficiency and Reliability

## Correctness and completeness

Correctness asks whether an algorithm produces the right result for the cases it handles. Completeness asks whether it includes all necessary requirements, conditions, and cases.

For example, a withdrawal algorithm that checks the account balance but never checks whether the requested amount is greater than zero is incomplete. It has omitted an important rule.

## Efficiency

Efficiency concerns the resources an algorithm uses, especially time and memory.

A simple introduction to Big O notation:
- `O(1)` describes constant growth: the work stays broadly the same as the input size changes.
- `O(n)` describes linear growth: the work generally grows in proportion to the number of input items.

A search that checks each patient one at a time may need to examine up to `n` patients. This is linear time, `O(n)`.

Big O describes how resource use grows; it does not give an exact runtime for every machine or dataset.

## Reliability

Reliability concerns whether the algorithm behaves dependably in normal and unusual conditions. A booking algorithm may work for one request at a time but fail when two requests arrive simultaneously.

Checking availability and saving a booking are separate operations. The final reservation needs suitable protection, such as a database transaction and constraints, so two concurrent requests cannot both claim the same unique slot.

## Trade-offs and maintainability

A design may use less memory but take longer, or run faster while requiring more resources. These are trade-offs. The appropriate choice depends on requirements and constraints.

An understandable, organised algorithm is easier to maintain and improve.

## Edge cases and boundary values

An edge case is an unusual or extreme situation that deserves attention. Boundary values sit at the edges of an accepted range.

If scores from 0 through 100 are valid, useful boundary tests include:
- 0: lowest valid value;
- 1: just above the lower boundary;
- 99: just below the upper boundary;
- 100: highest valid value.

The values immediately outside the range, such as -1 and 101, can also help check rejection rules.

## Evaluation is broader than speed

A fast algorithm is not automatically good. Evaluate correctness, completeness, efficiency, reliability, maintainability, edge cases, and whether it meets the actual requirements.
