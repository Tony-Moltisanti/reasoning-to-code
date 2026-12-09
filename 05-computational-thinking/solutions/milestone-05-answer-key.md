# Milestone 5 — Comprehensive Assessment Answer Key

**Recorded result: 15/15 (100%)**

This key explains the reasoning behind each answer. The goal is to make it possible to relearn the concepts without needing the original lesson conversation.

| Q | Answer | Concept |
|---|---|---|
| 1 | B | Decomposition |
| 2 | B | Pattern recognition |
| 3 | B | Abstraction |
| 4 | B | Algorithm development |
| 5 | B | Processing |
| 6 | C | Input validation |
| 7 | B | Stopping condition |
| 8 | B | Tracing |
| 9 | B | Completeness |
| 10 | B | Linear growth |
| 11 | B | Boundary values |
| 12 | B | Dependency |
| 13 | C | Pattern recognition |
| 14 | C | Abstraction |
| 15 | C | Integrated problem-solving and reliability |

## Detailed explanations

### 1. B — Decomposition
The application is divided into meaningful areas with different responsibilities. That is decomposition. A dependency may exist between the parts, but the question is about dividing the overall system.

### 2. B — Pattern recognition
The same sequence of receiving, validating, processing, and saving is repeated. Identifying that repeated structure is pattern recognition. It may suggest a reusable approach, but each operation may still have its own rules.

### 3. B — Product quantities received, sold, and remaining
Abstraction selects the information relevant to the current calculation. Stock quantities affect remaining stock. Staff preferences and unrelated customer details do not.

### 4. B — Precise, ordered steps with conditions and outcomes
An algorithm must explain what happens and in what order. “Book correctly” is too vague because it does not define validation, availability, saving, or failure handling.

### 5. B — Checking the balance
Receiving the transfer amount is input. Checking whether sufficient balance exists is processing because the algorithm evaluates information. Displaying approval is output.

### 6. C — Reject the invalid quantity and explain the problem
A value can have the correct data type and still violate a rule. `-12` is numeric, but it is not greater than zero. Silently changing it to 12 would invent the user's intended value.

### 7. B — Stop when all transactions in the selected batch have been processed
The stopping condition should match the purpose of the loop. Once the selected batch is complete, the loop should stop. Continuing indefinitely is not a valid completion rule.

### 8. B — 900
Trace the assignments in order:
- Start: 1,000.
- Subtract 300: 700.
- Add 200 to the current value: 900.
- Output: 900.

### 9. B — The algorithm is incomplete
The algorithm omits an important booking condition. A patient may already have another appointment at the same time. A solution can handle the conditions it checks correctly and still be incomplete because a necessary condition is missing.

### 10. B — The amount of searching generally increases
When an algorithm checks items one by one, a larger list generally requires more checks. This is a simple example of linear growth, written `O(n)`. In the worst case, it may inspect every item.

### 11. B — 0, 1, 99, 100
The valid range is inclusive. Zero and 100 are the valid boundaries; 1 and 99 are just inside those boundaries. Values such as -1 and 101 would also be useful to check rejection just outside the range.

### 12. B — A dependency between components
The transfer component needs account information from account management. This describes a dependency. It is not the act of dividing the system (decomposition), nor does it by itself specify the order of operations (sequence).

### 13. C — Pattern recognition
The same order-processing structure appears repeatedly. Recognising that repetition is pattern recognition.

### 14. C — Product prices and quantities
These values are needed to calculate the cart total. The other options do not affect that calculation, although some could be relevant to other tasks such as delivery or personalisation.

### 15. C — Re-examine and improve the algorithm
A preliminary availability check is not sufficient when two requests can occur simultaneously. The final reservation must be protected so only one request can claim a unique slot. The revised solution must then be evaluated to ensure it prevents duplicates without blocking legitimate bookings.

## Assessment record

- Correct answers: 15
- Incorrect answers: 0
- Score: 100%

## Revision advice

If returning to this assessment later:
1. Attempt all questions without the key.
2. Explain the reasoning in a sentence or two.
3. For each question, invent a different example of the same concept.
4. Revisit the corresponding lesson if you can identify the correct option but cannot explain why.
