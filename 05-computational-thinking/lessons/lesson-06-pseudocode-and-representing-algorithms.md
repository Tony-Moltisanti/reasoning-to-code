# Lesson 6 — Pseudocode and Representing Algorithms

## What is pseudocode?

Pseudocode is a structured way to describe an algorithm using plain language and programming-like conventions. It is not executable code and does not belong to one specific programming language.

Example:

```text
INPUT score

IF score >= 50
    OUTPUT "Pass"
ELSE
    OUTPUT "Fail"
END IF
```

This expresses the logic without requiring PHP syntax.

## Tracing an algorithm

Tracing means following the instructions in order and tracking how values change.

Example:

```text
SET balance = 1000
SET balance = balance - 300
SET balance = balance + 200
OUTPUT balance
```

Trace:
- Start at 1,000.
- Subtract 300: balance becomes 700.
- Add 200: balance becomes 900.
- Output 900.

Tracing is useful for checking whether the steps behave as expected.

## Variables and assignment

A variable holds a value. An assignment updates the value held by that variable. In the example above, each `SET balance` replaces the previous value with the newly calculated value.

## Loops

A `WHILE` loop repeats while its condition remains true. A loop must have a stopping condition and a way for the process to reach that condition. Otherwise, it may become an infinite loop.

## Translating pseudocode into PHP

Pseudocode can help organise and examine the logic before writing language-specific code. When translating it into PHP, the syntax changes, but the underlying algorithm should remain the same.

## Logical correctness and syntactical correctness

- **Logical correctness:** The steps and decisions represent the intended solution.
- **Syntactical correctness:** The code follows the grammar and rules of the programming language.

Code can have valid syntax but incorrect logic. A sound algorithm can also be written with a syntax error. Both need attention.
