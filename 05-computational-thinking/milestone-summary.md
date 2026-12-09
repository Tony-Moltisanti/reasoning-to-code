# Milestone 5 Summary — Computational Thinking

**Status:** Complete  
**Lessons:** 8 of 8  
**Comprehensive assessment:** 15/15 (100%)

## What computational thinking means

Computational thinking is a systematic way to understand problems and develop solutions that can be followed, evaluated, and improved. It is not the same thing as programming. It can be used before any code is written and in situations that do not involve computers.

The central skills covered in this milestone are:

1. **Decomposition:** Break a large problem or system into smaller, manageable parts.
2. **Pattern recognition:** Identify meaningful similarities and repeated structures.
3. **Abstraction:** Focus on information relevant to the task and set aside irrelevant detail.
4. **Algorithm development:** Create precise, ordered instructions for solving a problem.
5. **Evaluation:** Examine whether a solution is correct, complete, efficient, reliable, and suitable for its constraints.

## Important distinctions

- Decomposition breaks a whole into parts; dependency describes when one part needs another; sequence describes the order of operations.
- Pattern recognition identifies similarities, but similar symptoms do not prove a shared cause. A pattern may be coincidental or superficial.
- Abstraction removes irrelevant detail, not information needed to solve the problem. Over-abstraction can hide necessary information.
- An algorithm is a clear procedure; pseudocode is a structured, language-independent way to express that procedure.
- Correctness asks whether the algorithm produces the right result. Completeness asks whether it accounts for all necessary requirements and conditions.
- Efficiency concerns resources such as time and memory. Reliability concerns whether the algorithm behaves dependably, including under unusual or simultaneous conditions.
- A numeric input is not automatically valid. It must also satisfy the rules for that input.
- A loop needs a clear stopping condition.
- A solution that works for ordinary cases may still fail at boundaries, with invalid inputs, or when requests happen simultaneously.

## Key algorithm principles

A useful algorithm should:
- identify its inputs, processing, and outputs;
- validate inputs before relying on them;
- state conditions precisely;
- put operations in a safe and logical order;
- include appropriate error handling;
- have a clear stopping condition when repetition is used;
- account for important edge cases and boundary values;
- be evaluated and improved when weaknesses are found.

For example, a clinic booking process should not send a successful confirmation before the appointment has actually been saved. Checking availability and saving a booking are separate operations. If two patients try to claim the same slot at the same time, the final save must be protected by appropriate transaction and database rules.

## Assessment result

The comprehensive assessment contained 15 questions. All 15 were answered correctly: **15/15 (100%)**.

## Course progress

- Milestone 1 — Understanding Logic: Complete
- Milestone 2 — Building Reasoning Ability: Complete
- Milestone 3 — Conditional Logic: Complete
- Milestone 4 — Analytical Problem-Solving: Complete
- Milestone 5 — Computational Thinking: Complete
- Milestone 6 — Programming Logic (PHP): Next
- Milestone 7 — Software Testing: Upcoming
- Milestone 8 — Advanced Testing Engineering: Upcoming

The next milestone translates the reasoning and algorithms developed here into PHP programming logic. Dedicated practical software testing remains scheduled for Milestone 7.
