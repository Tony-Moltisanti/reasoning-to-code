# Computational Thinking — Quick Reference

## The five skills
- **Decomposition:** What smaller parts make up this problem?
- **Pattern recognition:** What meaningful structures repeat?
- **Abstraction:** What information matters for this specific task?
- **Algorithm development:** What exact steps solve the problem?
- **Evaluation:** How do I know the solution is good enough and safe?

## Input, processing, output
- Input: what enters?
- Processing: what is done?
- Output: what result is produced?

## Algorithm review
- Are instructions precise?
- Are steps in the correct order?
- Are all required conditions present?
- Are inputs validated?
- Are invalid cases handled?
- Do loops stop?
- Is success confirmed before it is reported?
- Can simultaneous operations conflict?
- Are boundaries and edge cases considered?

## Key distinctions
- Decomposition = parts; dependency = needs; sequence = order.
- Pattern = similarity; cause = explanation supported by evidence.
- Abstraction = remove irrelevant detail; do not remove necessary rules.
- Correctness = right result; completeness = all necessary conditions covered.
- Efficiency = resource use; reliability = dependable behaviour.
- Pseudocode = representation of an algorithm; it is not executable code.
- Syntax = language grammar; logic = reasoning expressed by the code.

## Introductory complexity
- `O(1)`: constant growth.
- `O(n)`: linear growth; work grows with the number of items.
Big O describes growth, not exact seconds.

## Boundary example
For an inclusive accepted range 0–100:
- valid boundaries: 0 and 100;
- values just inside: 1 and 99;
- values just outside: -1 and 101.

## Safe booking principle
Checking availability and saving a booking are not the same operation. Protect the final reservation against competing requests, and confirm only after the save succeeds.
