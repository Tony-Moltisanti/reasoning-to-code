# Lesson 1 — From Algorithms to Programming

## Purpose
Connect the reasoning from earlier milestones to executable PHP. Before writing code, understand the problem, its inputs, its rules and its expected output.

## The problem-solving chain
1. **Problem:** What needs to be achieved?
2. **Requirements:** What information and rules matter?
3. **Algorithm:** What ordered method solves the problem?
4. **Pseudocode:** How can the method be described without language-specific syntax?
5. **Program:** How is the algorithm implemented in PHP?
6. **Verification:** Does the program meet the requirement?

An algorithm is the method; PHP is a language used to implement it.

### Worked example
Problem: calculate a booking total from a price and quantity.

Pseudocode:
```text
RECEIVE price
RECEIVE quantity
CALCULATE total = price × quantity
DISPLAY total
```

PHP:
```php
$price = 5000;
$quantity = 2;
$total = $price * $quantity;
echo $total; // 10000
```

## Statements, expressions and variables
A **statement** is an instruction. An **expression** evaluates to a value.

```php
$total = $price * $quantity;
```
The multiplication is an expression; the complete line is an assignment statement.

A variable is a named place to hold a value. PHP variable names begin with `$` and are case-sensitive.

```php
$patientName = "Mary";
$age = 25;
$balance = 1250.50;
$isActive = true;
```

Assignment (`=`) stores or replaces a value:
```php
$status = "Pending";
$status = "Confirmed"; // current value is now "Confirmed"
```
Do not confuse assignment with comparison (`==` or `===`).

## Common data types
- `string`: text, such as `"Pending"`.
- `int`: whole number, such as `25`.
- `float`: fractional number, such as `1250.50`.
- `bool`: `true` or `false`.
- `array`: a collection of key/value elements.
- `null`: absence of a value.

`25` is an integer; `"25"` is a string. Similar appearance does not mean identical type.

PHP is dynamically typed, so a variable can hold values of different types at different times. Explicit casts include `(int)`, `(float)`, `(string)` and `(bool)`. Casting is not a substitute for validating untrusted input.

## Display versus return
`echo` displays output. `return` sends a value back to the caller and ends the function.

```php
function calculateTotal(int $price, int $quantity): int
{
    return $price * $quantity;
}

$total = calculateTotal(5000, 2);
echo $total; // 10000
```

## Trace any short program
Ask: What values are assigned? What are their types? Which expressions are evaluated? In what order? Which variables change? What is returned or displayed?

## Common mistakes
- Treating a numeric-looking string as an integer without checking.
- Confusing `=` with `===`.
- Forgetting that reassignment replaces a previous value.
- Expecting `return` to display automatically.
- Writing code before identifying inputs and outputs.

## Practice
1. Identify the types of `"Confirmed"`, `42`, `19.5` and `false`.
2. What is `$status` after assigning `"Pending"` and then `"Confirmed"`?
3. Explain algorithm versus PHP program.
4. Predict the output of `$price = 3000; $quantity = 3; echo $price * $quantity;`.
5. Explain why `echo` and `return` are different.

## Summary
Programming implements a reasoning process. Variables hold values, data types describe them, expressions produce results and statements execute instructions.
