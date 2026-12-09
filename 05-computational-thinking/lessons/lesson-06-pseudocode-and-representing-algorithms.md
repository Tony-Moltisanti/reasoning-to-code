# Lesson 6 — Pseudocode and Representing Algorithms

## Learning objectives

You should be able to:
- define pseudocode and explain what it is not;
- read simple pseudocode;
- trace instructions in order;
- track variable values after assignments;
- understand conditional branches and loops;
- distinguish logical correctness from syntax correctness;
- explain why pseudocode is useful before PHP.

## 1. What is pseudocode?

Pseudocode is a structured way to express an algorithm using ordinary language and programming-like conventions.

It is:
- easier to read than many programming languages;
- focused on the logic and order of operations;
- independent of one specific language's exact syntax.

It is not:
- a programming language;
- executable PHP;
- a substitute for clear reasoning.

Different people may write pseudocode with slightly different conventions. The important thing is that the meaning is unambiguous.

## 2. A simple conditional

```text
INPUT score

IF score >= 50
    OUTPUT "Pass"
ELSE
    OUTPUT "Fail"
END IF
```

Read it from top to bottom:
1. receive a score;
2. compare it with 50;
3. if the score is at least 50, output Pass;
4. otherwise, output Fail;
5. finish the conditional.

The symbol `>=` means greater than or equal to. Therefore, exactly 50 produces Pass.

## 3. Tracing an algorithm

Tracing means simulating the instructions manually. Keep track of the current value of each variable after every assignment.

Example:

```text
SET balance = 1000
SET balance = balance - 300
SET balance = balance + 200
OUTPUT balance
```

Trace:
- First instruction: `balance` becomes 1,000.
- Second instruction: subtract 300 from the current balance; it becomes 700.
- Third instruction: add 200 to the current balance; it becomes 900.
- Final instruction: output 900.

The important point is that the second and third instructions use the current value, not the original value.

## 4. Variables and assignment

A variable is a named place to hold a value while an algorithm runs.

An assignment stores a value in a variable. A later assignment can replace the earlier value.

For example:
```text
SET quantity = 5
SET quantity = quantity + 2
```
After the second instruction, quantity is 7.

Do not read assignment as a mathematical statement that both sides are permanently equal. In an algorithm, assignment changes the stored value.

## 5. Tracing conditions

Example:
```text
SET age = 16

IF age >= 18
    OUTPUT "Adult"
ELSE
    OUTPUT "Minor"
END IF
```

The condition asks whether 16 is greater than or equal to 18. It is false, so the algorithm follows the ELSE branch and outputs “Minor”.

To trace a conditional:
1. identify the current variable values;
2. evaluate the condition as true or false;
3. follow only the branch selected;
4. continue until the algorithm ends.

## 6. Tracing loops

Example:
```text
SET number = 2

WHILE number < 8
    OUTPUT number
    SET number = number + 2
END WHILE
```

Trace:
- number is 2; 2 < 8 is true; output 2; update to 4.
- 4 < 8 is true; output 4; update to 6.
- 6 < 8 is true; output 6; update to 8.
- 8 < 8 is false; stop.

Output: 2, 4, 6.

The loop stops because the condition becomes false. The update is essential; without it, the value might remain 2 and the loop could continue forever.

## 7. Translation into PHP

Pseudocode helps us reason before dealing with language-specific punctuation and syntax.

Pseudocode:
```text
IF balance >= amount
    OUTPUT "Transfer may proceed"
ELSE
    OUTPUT "Insufficient balance"
END IF
```

PHP uses its own syntax for variables, conditions, braces, and output. The exact characters change, but the underlying decision should remain the same.

Do not start by memorising syntax without understanding what the instructions are meant to do.

## 8. Logical correctness vs syntactical correctness

**Logical correctness** asks whether the steps express the intended reasoning.

**Syntactical correctness** asks whether the code follows the grammar of the programming language.

A PHP program can have valid syntax but the wrong condition. For example, checking `balance > amount` when the requirement allows a transfer equal to the balance may be logically wrong even if PHP accepts it.

Conversely, a sound algorithm can be translated with a missing bracket or semicolon, causing a syntax error.

Both kinds of correctness matter, but they are different questions.

## 9. Common mistakes

- Forgetting that a variable changes after assignment.
- Evaluating a condition using an old value.
- Following both branches of an IF/ELSE instead of only the selected branch.
- Stopping a loop too early or too late.
- Forgetting the update that moves a loop toward its stopping condition.
- Assuming pseudocode must follow PHP syntax.
- Treating valid syntax as proof that the logic is correct.

## 10. Practice prompts

Trace each one by hand:
1. Start `total` at 10, add 5, then multiply by 2. What is the result?
2. Set `score` to 50. Does `score >= 50` evaluate to true?
3. Set `count` to 1 and increase it by 1 while it is less than 4. Which values are output if output happens before the increase?
4. Explain why a loop that never changes the value used in its condition may not stop.

## 11. Self-explanation check

Teach someone how to trace a short algorithm without using a programming language. If you can explain each variable change and each decision, you understand the procedure rather than merely recognising the symbols.
