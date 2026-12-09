# Milestone 5 — Computational Thinking
## Expanded Milestone Summary

**Status:** Complete  
**Lessons:** 8 of 8  
**Comprehensive assessment:** 15/15 (100%)

## 1. What this milestone was about

Computational thinking is a systematic approach to understanding problems and developing solutions that can be followed, checked, and improved. It helps a person move from a vague request to a clear explanation of what needs to happen.

It is not synonymous with programming. Programming is the act of expressing instructions in a language a computer can execute. Computational thinking is part of the reasoning used to design those instructions. It can be practised with ordinary situations, written procedures, or business processes before any code is written.

## 2. The five central skills

### Decomposition
Break a complex problem or system into smaller parts that are easier to understand and manage. Each part should have a meaningful responsibility. Decomposition helps control complexity, but splitting something into too many tiny pieces can make the overall structure harder to understand.

### Pattern recognition
Look for meaningful similarities, repetitions, and structures. A repeated process may suggest a reusable approach. A repeated symptom may be a clue during an investigation, but it does not prove that every case has the same cause.

### Abstraction
Focus on information that matters to the current task and set aside irrelevant detail. Relevance depends on the question being answered. Abstraction is not permission to ignore requirements, risks, or inconvenient facts.

### Algorithm development
Create a clear, finite, ordered procedure. A useful algorithm identifies inputs, processing, decisions, outputs, validation, and error handling. It should not depend on a human guessing what vague instructions mean.

### Evaluation
Examine whether a solution is correct, complete, efficient, reliable, maintainable, and suitable for its constraints. Evaluation includes ordinary cases, invalid inputs, boundaries, failures, and situations such as simultaneous requests.

## 3. Important distinctions to retain

| Concepts | Difference |
|---|---|
| Decomposition vs dependency | Decomposition divides a whole into parts. A dependency means one part needs information or a service from another. |
| Dependency vs sequence | Dependency describes a need or relationship. Sequence describes the order in which operations happen. |
| Pattern vs cause | A pattern is an observed similarity. It is not proof that one cause explains every occurrence. |
| Abstraction vs omission | Abstraction removes irrelevant detail. Omitting a necessary condition makes the model or solution incomplete. |
| Algorithm vs pseudocode | An algorithm is the procedure. Pseudocode is one way to write that procedure in a structured, language-independent form. |
| Input vs processing vs output | Input enters the process; processing transforms or evaluates it; output is the result produced or communicated. |
| Correctness vs completeness | Correctness concerns whether the result is right. Completeness concerns whether all necessary requirements and cases are covered. |
| Efficiency vs reliability | Efficiency concerns resource use, such as time and memory. Reliability concerns dependable behaviour across expected and difficult conditions. |
| Syntax vs logic | Syntax concerns language grammar. Logic concerns whether the instructions express the intended reasoning. |

## 4. A reusable problem-solving sequence

When facing a new problem, use this sequence as a guide rather than a rigid formula:

1. State the problem in specific terms. What is happening, and what should happen instead?
2. Identify known facts, assumptions, unknowns, requirements, and constraints.
3. Decompose the problem into meaningful responsibilities or stages.
4. Identify dependencies and determine which operations must happen before others.
5. Look for meaningful repeated structures without assuming that similarity proves a common cause.
6. Abstract the information needed for the particular decision.
7. Design an algorithm with explicit inputs, validation, decisions, actions, outputs, and failure handling.
8. Trace the algorithm using sample values and different paths.
9. Evaluate correctness, completeness, efficiency, reliability, boundaries, and unusual conditions.
10. Improve the solution when evidence reveals a weakness, then evaluate it again.

## 5. Algorithm principles

A dependable algorithm should:
- state what information it receives;
- validate inputs against both data-type expectations and business rules;
- make decisions using explicit conditions;
- perform operations in a safe order;
- avoid claiming success before success is confirmed;
- define what happens when a step fails;
- include a clear stopping condition for repetition;
- consider edge cases and boundary values;
- avoid unintended repeated actions;
- be understandable enough to review and maintain.

## 6. Clinic booking example: combining the skills

Suppose a clinic system sometimes gives the same appointment slot to two patients.

- **Understand the problem:** The issue is not merely that the screen displayed availability. The system has allowed two claims on one slot.
- **Decompose:** Separate request validation, patient eligibility, availability checking, saving/reserving, and confirmation.
- **Dependencies:** Booking depends on valid patient details and a valid doctor/time slot.
- **Sequence:** Validate before saving; confirm only after the save succeeds.
- **Pattern recognition:** Check whether the failures share a meaningful pattern, such as simultaneous requests.
- **Abstraction:** Focus on patient, doctor, date, time, existing reservations, and save outcome for this investigation.
- **Algorithm:** Specify the exact checks and actions.
- **Evaluation:** A simple availability check may be insufficient if two requests arrive at nearly the same time. The final reservation needs protection through appropriate transaction and database constraints.
- **Iteration:** Test the revised procedure, including simultaneous attempts and legitimate bookings, to check both the intended fix and unintended consequences.

## 7. What this milestone prepares you for

Milestone 5 prepares you to translate carefully reasoned procedures into PHP in Milestone 6. Later, these same habits will support test design: decomposing requirements, identifying patterns, selecting relevant conditions, constructing test steps, and evaluating outcomes. Dedicated practical software testing remains in Milestone 7.

## 8. Completion record

All eight lessons were completed. The comprehensive assessment result was **15/15 (100%)**. The result shows that the learner correctly identified and applied the central skills across banking, inventory, clinic booking, school, and e-commerce examples.
