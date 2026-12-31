# Lesson 2 — Operators and Expressions

## Purpose
Operators act on values. To reason accurately, know what each operator means and the order in which an expression is evaluated.

An **operand** is a value an operator acts on. In `$price * $quantity`, the variables are operands and `*` is the operator.

## Arithmetic operators
| Operator | Meaning | Example | Result |
|---|---|---|---:|
| `+` | Addition | `8 + 3` | 11 |
| `-` | Subtraction | `8 - 3` | 5 |
| `*` | Multiplication | `8 * 3` | 24 |
| `/` | Division | `8 / 2` | 4 |
| `%` | Remainder | `8 % 3` | 2 |
| `**` | Exponentiation | `2 ** 3` | 8 |

## Precedence and associativity
Parentheses are evaluated first. Exponentiation comes before multiplication/division/remainder, which come before addition/subtraction. Multiplication and division share precedence; addition and subtraction also share precedence and evaluate left to right.

```php
$result = 20 - 4 * 3 + 2;
```
First `4 * 3 = 12`, then `20 - 12 + 2 = 10`. Addition does not take precedence over subtraction. Use parentheses when they clarify intent.

## Assignment
`=` assigns. Compound assignment updates an existing value:
```php
$count = 5;
$count += 2; // 7
$count -= 1; // 6
$count *= 3; // 18
$count++;    // 19
$count--;    // 18
```

## Comparisons
Comparison expressions produce Boolean results.

| Operator | Meaning |
|---|---|
| `==` | Equal under PHP's comparison rules |
| `===` | Identical value and type |
| `!=` | Not equal |
| `!==` | Not identical |
| `>`, `<` | Greater than, less than |
| `>=`, `<=` | Greater/less than or equal |

Prefer strict comparisons when the expected type is known:
```php
var_dump(5 === "5"); // false
```
Loose comparison may perform type juggling; do not assume it behaves like strict comparison.

## Logical operators
- `&&` (AND): both operands must be true.
- `||` (OR): at least one operand must be true.
- `!` (NOT): reverses a Boolean.
- `xor`: true when exactly one operand is true.

| A | B | A && B | A \|\| B | A xor B |
|---|---|---|---|---|
| false | false | false | false | false |
| false | true | false | true | true |
| true | false | false | true | true |
| true | true | true | true | false |

```php
if ($isLoggedIn && !$isSuspended) {
    echo "Access permitted";
}
```

## Short-circuit evaluation
With `&&`, a false left operand means PHP need not evaluate the right operand. With `||`, a true left operand means PHP need not evaluate the right operand. Avoid hiding essential side effects inside expressions that may be skipped.

## String concatenation
The dot (`.`) joins strings; `.=` appends to an existing string.
```php
$message = "Mary" . " booked " . "Consultation";
$message .= " today";
```
Do not confuse `.` with arithmetic `+`.

## Common mistakes
- Assuming addition precedes subtraction.
- Confusing assignment and comparison.
- Treating `==` and `===` as interchangeable.
- Thinking AND needs only one true operand.
- Confusing concatenation with addition.
- Leaving complicated expressions without clarifying parentheses.

## Practice
1. Evaluate `20 - 4 * 3 + 2`.
2. Evaluate `(20 - 4) * 3 + 2`.
3. Evaluate `8 % 3`.
4. Evaluate `5 === "5"`.
5. Evaluate `true && false`, `true || false` and `true xor true`.
6. Find `$count` after `$count = 4; $count += 3; $count--;`.
7. State the result of `"Mary" . " booked " . "Consultation"`.

## Summary
Operators perform calculations, comparisons, assignments and logical combinations. Accurate tracing depends on meaning, precedence and associativity.
