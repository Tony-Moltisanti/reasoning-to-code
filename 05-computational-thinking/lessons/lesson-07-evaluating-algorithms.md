# Lesson 7 — Evaluating Algorithms: Correctness, Efficiency and Reliability

## Learning objectives

You should be able to:
- distinguish correctness from completeness;
- explain efficiency in terms of time and memory;
- understand introductory Big O examples;
- recognise reliability concerns;
- explain trade-offs and maintainability;
- identify edge cases and boundary values;
- evaluate algorithms beyond the ordinary successful path.

## 1. Why evaluation is necessary

An algorithm may look sensible and still fail important cases. Evaluation asks whether the proposed procedure is suitable for its real purpose.

Do not judge an algorithm only by whether it works once with a convenient input. Examine its requirements, assumptions, failure paths, resource use, and behaviour under pressure.

## 2. Correctness

Correctness asks: **Does the algorithm produce the intended result when it is given the relevant inputs and conditions?**

Example: if the requirement is to calculate the total price of three items at ₦500 each, the correct total is ₦1,500.

A calculation that outputs ₦1,000 is incorrect.

Correctness must be judged against the actual requirement. A result can be internally consistent but still violate what the system was supposed to do.

## 3. Completeness

Completeness asks: **Has the algorithm accounted for all necessary requirements and conditions?**

Suppose a withdrawal algorithm checks whether the account has enough balance but does not reject a zero or negative withdrawal amount.

It may work for ordinary positive amounts, but it is incomplete because an important rule is missing.

A useful review question is: “What necessary condition have I not checked?”

## 4. Efficiency: time and memory

Efficiency concerns the resources needed to perform the work.

- **Time efficiency:** How does the amount of work or runtime grow as the input grows?
- **Space efficiency:** How much memory does the algorithm use?

An algorithm that checks each patient in a list one at a time may need to inspect every patient in the worst case. If there are `n` patients, the number of checks grows roughly with `n`.

## 5. Introductory Big O notation

Big O notation describes how resource use grows with input size, especially as the input becomes large. It does not give an exact number of seconds.

### O(1) — constant growth
The amount of work stays broadly constant as the input size changes.

Example: retrieving a value directly by a suitable key from a data structure is often treated as constant-time in a simplified model.

### O(n) — linear growth
The amount of work grows in proportion to the number of items.

Example: checking a list one item at a time may require up to `n` comparisons.

If the list doubles, the work may roughly double in this simple model.

Big O is a model of growth, not a promise about exact runtime. Real performance also depends on hardware, implementation, data structure, and other factors.

## 6. Trade-offs

An algorithm may use less memory but take more time. Another may use more memory to reduce repeated work.

A trade-off means improving one quality may cost something in another. There is not always one universally best design. The appropriate choice depends on the requirements and constraints.

## 7. Reliability

Reliability asks whether the algorithm behaves dependably across expected and difficult conditions.

Examples:
- Does it handle invalid input?
- Does it handle a missing record?
- Does it report failure accurately?
- Does it behave correctly if an external service is unavailable?
- Does it remain safe when two users act at nearly the same time?

### Simultaneous booking example

Two patients request the same appointment slot at nearly the same time. Both requests may check availability before either request saves the booking.

If the system relies only on the preliminary check, both may believe the slot is free.

The final reservation must be protected by an appropriate atomic operation, transaction, or database constraint. The important lesson is that a sequence that works for one request at a time may not be reliable under concurrency.

## 8. Maintainability

Maintainability concerns how easily a solution can be understood, corrected, extended, and safely changed.

Clear responsibilities, meaningful names, limited duplication, and well-structured steps can make an algorithm easier to maintain.

A very short algorithm is not automatically maintainable. A very complicated design is not automatically powerful. Clarity matters.

## 9. Edge cases and boundary values

An **edge case** is an unusual or extreme situation that deserves special attention.

A **boundary value** is at or near the edge of an accepted range.

If an exam score must be between 0 and 100 inclusive:
- 0 is the lowest valid value;
- 1 is just inside the lower boundary;
- 99 is just inside the upper boundary;
- 100 is the highest valid value;
- -1 and 101 are just outside the valid range.

Testing values only in the middle, such as 40 or 60, may miss mistakes in the boundary conditions.

## 10. A practical evaluation checklist

Ask:
1. Does the algorithm meet the stated requirement?
2. Are all necessary conditions included?
3. Are valid inputs accepted and invalid inputs rejected appropriately?
4. Are boundaries handled correctly?
5. Does every branch have a defined outcome?
6. Do loops stop?
7. Are failures handled truthfully?
8. Can repeated or simultaneous actions cause duplicates or conflicts?
9. Is resource use acceptable?
10. Can another person understand and maintain the solution?

## 11. Common mistakes

- Equating “works in my example” with correctness.
- Forgetting a necessary condition and calling the algorithm complete.
- Assuming the fastest algorithm is always best.
- Confusing Big O growth with exact elapsed time.
- Ignoring simultaneous requests.
- Testing only typical values and not boundaries.
- Treating reliability and efficiency as the same property.

## 12. Practice prompts

1. A score algorithm accepts 0–100 but rejects 100. Which boundary has a problem?
2. A search checks each record one by one. What happens to work as the list grows?
3. A booking algorithm works for one patient but allows duplicate bookings under simultaneous requests. Which quality is weak?
4. An algorithm uses less memory but takes longer. What kind of design consideration is this?
5. A payment process reports success when the external service times out. What is the reliability problem?

## 13. Self-explanation check

Explain correctness, completeness, efficiency, reliability, and maintainability using one example system. Avoid using the terms as synonyms.
