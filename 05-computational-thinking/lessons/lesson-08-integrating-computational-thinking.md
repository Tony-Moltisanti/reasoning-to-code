# Lesson 8 — Integrating Computational Thinking into Complete Solutions

## Bringing the skills together

A complete solution uses the computational thinking skills together rather than treating them as isolated techniques.

Consider a clinic booking system:
1. Understand the problem and identify requirements and constraints.
2. Decompose the system into responsibilities such as patient details, doctor availability, appointment booking, saving, and notification.
3. Recognise meaningful patterns in repeated validation and booking operations.
4. Abstract the information needed for the current task.
5. Develop a precise algorithm with inputs, validation, conditions, saving, outputs, and error handling.
6. Evaluate the algorithm for correctness, completeness, efficiency, reliability, and edge cases.
7. Improve the solution when evaluation reveals weaknesses.

## A safer booking sequence

A simplified booking procedure could:
- receive the patient's and requested appointment details;
- validate required information;
- check that the patient is eligible to book;
- check the requested slot;
- attempt to reserve and save the slot safely;
- confirm only after successful saving;
- communicate failure accurately if the operation does not succeed.

A preliminary availability check alone cannot prevent simultaneous requests from competing for the same slot. The final save must be protected by suitable transaction and database rules.

## Recognising and correcting weaknesses

Examples of weaknesses include:
- missing input validation;
- confirmation sent before a successful save;
- an incomplete availability rule;
- duplicate bookings under simultaneous requests;
- failure to handle uncertain outcomes after a network interruption.

Do not assume that a proposed correction is successful merely because it sounds reasonable. Evaluate and verify the revised process.

## Iterative problem-solving

Computational thinking is iterative. New evidence or a newly discovered edge case may require revisiting decomposition, abstraction, or the algorithm itself. Improving a solution is part of the process, not an admission that the original reasoning was useless.

## Computational thinking and programming

Computational thinking is broader than programming. Once the algorithm is clear, it can be translated into PHP. The programming language expresses the solution; it should not replace the reasoning needed to design it.
