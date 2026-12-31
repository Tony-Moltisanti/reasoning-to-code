# Milestone 6 — Assessment and Practice

Attempt these questions before consulting `answer-key.md`. For code-tracing questions, write intermediate values and explain the execution path.

## A. Foundations
1. Which is a string? A. `42` B. `false` C. `"42"` D. `42.0`
2. What is `$status` after `$status = "Pending"; $status = "Confirmed";`? A. Pending B. Confirmed C. Both D. Null
3. Distinguish an algorithm from a PHP program.
4. What is displayed by `$price = 3000; $quantity = 3; echo $price * $quantity;`? A. 3000 B. 3 C. 9000 D. 6000

## B. Operators
5. `20 - 4 * 3 + 2`? A. 10 B. 14 C. 50 D. 6
6. `(20 - 4) * 3 + 2`? A. 10 B. 50 C. 48 D. 66
7. `8 % 3`? A. 1 B. 2 C. 3 D. 2.67
8. `5 === "5"`? A. true B. false C. 5 D. Error
9. `true && false`? A. true B. false C. null D. Error
10. `$count = 4; $count += 3; $count--;` leaves what value? A. 4 B. 6 C. 7 D. 8
11. `"Mary" . " booked " . "Consultation"` produces? A. MaryConsultation B. Mary booked Consultation C. Mary booked D. Consultation Mary

## C. Conditions
12. With `$age = 17`, an `if ($age >= 18) ... else ...` displays? A. Eligible B. Not eligible C. 17 D. Error
13. With `$score = 72`, branches `>= 80`, then `>= 60`, then `else` produce? A. Excellent B. Good C. Needs improvement D. All
14. If name valid=true, adult=false and service available=true, an AND of all three is? A. true B. false C. both D. Error
15. State one difference between `switch` and PHP 8 `match`.

## D. Loops
16. How many iterations for `$attempts = 0; while ($attempts < 3) { $attempts++; }`? A. 0 B. 2 C. 3 D. 4
17. Which loop always executes at least once? A. for B. foreach C. while D. do...while
18. `for ($i = 1; $i <= 3; $i++) { echo $i; }` displays? A. 012 B. 123 C. 1234 D. 0123
19. Explain `break` versus `continue`.
20. Given John Pending, Mary Confirmed and David Confirmed, what does a counter incremented only for Confirmed display? A. 1 B. 2 C. 3 D. 0

## E. Functions
21. In `greetPatient("Mary")`, identify the argument. A. function name B. `"Mary"` C. `$name` D. `function`
22. What does `return $price * $quantity` return for 2000 and 2? A. 2000 B. 2 C. 4000 D. It automatically displays 4000
23. Explain `echo` versus `return`.
24. `function calculatePayment(float $price, int $quantity = 2): float { return $price * $quantity; } echo calculatePayment(3500);` displays? A. 3500 B. 7000 C. 10500 D. Error

## F. Arrays
25. `$doctors[2]` in `["John", "Michael", "Sarah"]`? A. John B. Michael C. Sarah D. Error
26. How append `"Imaging"`? A. `$services[0] = "Imaging"` B. `$services[] = "Imaging"` C. `count($services) = "Imaging"` D. `unset($services)`
27. What does `$doctor["specialty"]` return when its value is `"Cardiology"`? A. Michael B. Cardiology C. specialty D. Error
28. What is `$students[1]["name"]` in `[["name"=>"John"],["name"=>"Mary"]]`? A. John B. Mary C. name D. Error
29. `count(["A", "B", "C"])`? A. 2 B. 3 C. 4 D. 0
30. Explain why `unset($numbers[1])` does not automatically reindex remaining numeric keys.

## G. Strings and integration
31. `trim("   Michael   ")`? A. Michael B. leading spaces remain C. trailing spaces remain D. unchanged
32. `substr("Consultation", 0, 4)`? A. Cons B. Consu C. sult D. Consultation
33. `$patients = explode(",", "John,Mary,David"); echo $patients[1];`? A. John B. Mary C. David D. all names
34. Why is `"pending" === "Pending"` false?
35. After trim, lowercase and ucfirst on `"  MARY  "`, then concatenating `" booked a Consultation"`, what is output? A. MARY... B. mary... C. Mary booked a Consultation D. Error
36. A function filters four appointments and collects only the two whose status is `"Confirmed"`. What does `count()` of the returned array display? A. 1 B. 2 C. 3 D. 4

## Reflection
- Which concept can you explain most confidently?
- Which concept still needs careful tracing?
- What assumption caused any incorrect answer?
- How would you explain the difference between a loop and a condition?
- What steps would you take before coding a booking rule?
