# Milestone 6 — Detailed Answer Key

## A. Foundations
1. **C — `"42"`** is a string because it is quoted. `42` is an integer, `42.0` a float and `false` a Boolean.
2. **B — Confirmed.** The second assignment replaces the first value.
3. An algorithm is an ordered method for solving a problem. A PHP program implements a method using PHP instructions.
4. **C — 9000.** `3000 * 3 = 9000`.

## B. Operators
5. **A — 10.** Multiplication first: `4 * 3 = 12`; then left-to-right addition/subtraction: `20 - 12 + 2 = 10`.
6. **B — 50.** Parentheses give 16; `16 * 3 + 2 = 50`.
7. **B — 2.** Eight divided by three leaves remainder two.
8. **B — false.** Strict comparison checks value and type; integer and string differ.
9. **B — false.** AND requires both operands true.
10. **B — 6.** Start 4, add 3 to get 7, decrement to 6.
11. **B — Mary booked Consultation.** The dot joins the three string parts.

## C. Conditions
12. **B — Not eligible.** 17 is not at least 18.
13. **B — Good.** 72 fails the first condition but satisfies the second.
14. **B — false.** AND requires every condition to be true; adult is false.
15. `match` uses strict identity comparison, returns a value and needs no `break`; `switch` is statement-oriented and may fall through without `break`.

## D. Loops
16. **C — 3.** The body runs with attempts 0, 1 and 2; then the condition is false.
17. **D — do...while.** Its condition is checked after the body.
18. **B — 123.** Values 1, 2 and 3 pass; 4 does not.
19. `break` exits the current loop. `continue` skips the rest of the current iteration and moves to the next.
20. **B — 2.** Mary and David satisfy the condition, so the counter increments twice.

## E. Functions
21. **B — `"Mary"`** is the argument; the parameter is the variable in the definition.
22. **C — 4000.** The function returns `2000 * 2`; it does not display automatically.
23. `echo` displays output. `return` sends a value to the caller and ends the function; the caller can store or use that value.
24. **B — 7000.** The omitted quantity uses its default of 2; `3500 * 2 = 7000`.

## F. Arrays
25. **C — Sarah.** Indexes are 0 John, 1 Michael, 2 Sarah.
26. **B — `$services[] = "Imaging";`** appends a new element.
27. **B — Cardiology.** The associative key maps to that value.
28. **B — Mary.** Outer index 1 selects the second inner array.
29. **B — 3.** There are three elements.
30. `unset()` removes an element but preserves the other keys. `array_values()` creates a sequentially reindexed array.

## G. Strings and integration
31. **A — Michael.** `trim()` removes whitespace at both ends.
32. **A — Cons.** Start at offset zero and extract four characters.
33. **B — Mary.** `explode()` creates John at index 0, Mary at 1 and David at 2.
34. Strict string comparison is case-sensitive; lowercase `p` differs from uppercase `P`.
35. **C — Mary booked a Consultation.** `trim()` removes edge spaces, `strtolower()` produces `mary`, `ucfirst()` produces `Mary`, and concatenation adds the rest.
36. **B — 2.** The returned array contains the two matching patients, so `count()` returns 2.

## How to learn from errors
For each missed question, locate the decisive line, record the value before and after it, identify the assumption that failed, and solve the question again without looking at the answer. Being able to explain the execution path is stronger evidence of understanding than guessing the correct option.
