# Lesson 3 — Conditional Statements in PHP

## Purpose
A conditional lets a program choose an action based on whether an expression is true or false. It translates a rule into executable control flow.

## `if` and `else`
```php
$age = 25;

if ($age >= 18) {
    echo "Eligible";
} else {
    echo "Not eligible";
}
```
If the condition is true, the first block runs; otherwise, the `else` block runs. Without an `else`, a false condition simply skips the block.

## `elseif` and ordering
```php
$score = 72;

if ($score >= 80) {
    echo "Excellent";
} elseif ($score >= 60) {
    echo "Good";
} elseif ($score >= 40) {
    echo "Pass";
} else {
    echo "Needs improvement";
}
```
Conditions are checked top to bottom. The first true branch executes, and the remaining branches are skipped. Put more specific or higher-priority conditions first when a broader condition could otherwise catch them.

## Combining conditions
```php
if ($isLoggedIn && !$isSuspended && ($isVerified || $isAdmin)) {
    echo "Continue";
}
```
Read the rule in words: the user must be logged in, not suspended, and either verified or an administrator. Parentheses make the intended grouping clear.

## Nested conditionals
A conditional may be placed inside another conditional when a decision depends on an earlier decision:
```php
if ($isLoggedIn) {
    if ($isVerified) {
        echo "Access permitted";
    } else {
        echo "Verification required";
    }
} else {
    echo "Please log in";
}
```
Excessive nesting can reduce readability; consider combining conditions or using early returns where appropriate.

## `switch`
```php
switch ($status) {
    case "Pending":
        echo "Awaiting confirmation";
        break;
    case "Confirmed":
        echo "Appointment confirmed";
        break;
    default:
        echo "Unknown status";
}
```
In traditional `switch`, `break` prevents execution from continuing into later cases. Without it, fall-through may occur. Use fall-through only intentionally.

## PHP 8 `match`
```php
$message = match ($status) {
    "Pending" => "Awaiting confirmation",
    "Confirmed" => "Appointment confirmed",
    default => "Unknown status",
};
```
`match` is an expression that returns a value, uses strict identity comparison and does not require `break`. If no arm matches and no `default` exists, PHP throws `UnhandledMatchError`.

## Short-circuiting
For `&&`, PHP can skip the right side when the left side is false. For `||`, it can skip the right side when the left side is true. This can avoid unnecessary work.

## Common mistakes
- Using independent `if` statements when only one branch should execute.
- Ordering `elseif` conditions so a broad condition catches values too early.
- Forgetting `break` in `switch`.
- Assuming `match` and `switch` have identical comparison rules.
- Misgrouping conditions.
- Assuming one true requirement is enough when the rule uses AND.

## Practice
1. What happens when an `if` condition is false and there is no `else`?
2. Which branch runs for score 72 in the example?
3. Explain why `&&` and `||` differ.
4. Why is `break` commonly used in `switch`?
5. Give one difference between `match` and `switch`.
6. Write a condition for logged in AND not suspended AND (verified OR admin).

## Summary
Conditionals encode decisions. Correctness depends on accurately translating the requirement, ordering branches appropriately and accounting for relevant outcomes.
