# Lesson 5 — Algorithms and Step-by-Step Thinking

## Learning objectives

You should be able to:
- define an algorithm and explain why precision matters;
- identify inputs, processing, and outputs;
- write steps in a safe order;
- use conditions and repetition;
- define stopping conditions;
- validate inputs and plan for failures;
- distinguish a successful result from an attempted operation.

## 1. What is an algorithm?

An algorithm is a finite, clear, ordered set of instructions for solving a problem or completing a task.

Each instruction should be understandable and sufficiently precise. A person or computer should not have to guess what “handle it correctly” means.

An algorithm is not necessarily code. It can be written in plain language, pseudocode, or later expressed in a programming language.

## 2. Inputs, processing, and outputs

A useful starting model is:

**Input → Processing → Output**

- **Input** is the information the algorithm receives.
- **Processing** is the work performed on the input: calculations, comparisons, decisions, or updates.
- **Output** is the result produced or communicated.

Example: calculate the total price of three items at ₦500 each.
- Input: unit price ₦500 and quantity 3.
- Processing: multiply 500 by 3.
- Output: ₦1,500.

Do not confuse the input with the work performed. Receiving a number is input; multiplying it is processing; displaying the total is output.

## 3. Precision and order

Consider these instructions:
1. send a booking confirmation;
2. attempt to save the booking.

This order is unsafe because the system may tell the patient that the booking succeeded even though saving later fails.

A better sequence is:
1. receive the request;
2. validate the required information;
3. check the booking rules;
4. attempt to reserve and save the slot;
5. verify the save result;
6. confirm success only if the save succeeded;
7. otherwise report that the booking was not completed.

Sequence is part of the algorithm's meaning. The same actions in a different order can produce a different and unsafe result.

## 4. Conditions and branches

A condition allows an algorithm to choose between paths.

Example:
- If score is at least 50, output “Pass”.
- Otherwise, output “Fail”.

The condition must be precise. “At least 50” includes 50. “Greater than 50” does not.

Conditions should reflect actual requirements, not assumptions.

## 5. Repetition and loops

A loop repeats an operation. For example, an inventory system may process each product in a selected delivery.

A loop needs:
- a starting point;
- a condition that determines whether to continue;
- an operation that makes progress;
- a stopping condition.

Example in plain language: “For each transaction in this batch, validate and process it. Stop when every transaction in the batch has been handled.”

Without a valid stopping condition or progress toward it, a loop may continue indefinitely.

## 6. Input validation

Validation checks whether supplied information is acceptable before the algorithm relies on it.

There are different levels:
- **Presence:** Was a required value supplied?
- **Type or format:** Is it a number, date, or identifier in the expected form?
- **Range:** Is it within allowed limits?
- **Business rule:** Does it satisfy the real-world rule?

A quantity of `-12` is numeric, but if the quantity must be greater than zero, it is invalid. The algorithm should reject it and explain why.

Do not silently change invalid information unless a clearly defined requirement authorises a specific correction. Guessing what the user intended can corrupt data.

## 7. Error handling and uncertain outcomes

A dependable algorithm defines what happens when an operation fails.

If a server connection fails before a request is sent, the operation may not have started. If the request was sent but the response was lost, the system may not know whether the operation completed.

Blindly retrying an uncertain money transfer or booking can create duplicates. A safer design checks the operation's status or uses a suitable unique request identifier/idempotency mechanism before retrying.

The key principle: do not report success without evidence of success, and do not assume failure merely because the response was not received.

## 8. Correctness, finiteness, and termination

An algorithm should produce the intended result for valid cases, handle invalid or exceptional cases appropriately, and reach a defined end.

An algorithm that gives the right answer for one example but never stops for another input is not dependable.

## 9. Worked example: safe stock update

Requirement: add received stock to the current stock balance.

A clear algorithm:
1. receive the product identifier and received quantity;
2. check that the product exists;
3. check that quantity is numeric and greater than zero;
4. retrieve the current stock value;
5. calculate new stock = current stock + received quantity;
6. save the new stock value;
7. verify the update succeeded;
8. display the updated quantity;
9. if a step fails, report the failure without displaying a false success.

This algorithm is more useful than “update stock” because it exposes the checks and outcome.

## 10. Common mistakes

- Writing vague instructions.
- Performing an irreversible action before validation.
- Sending confirmation before saving succeeds.
- Treating numeric input as automatically valid.
- Creating a loop without a stopping condition.
- Retrying an operation without checking whether the first attempt succeeded.
- Forgetting to define what happens when an operation fails.

## 11. Practice prompts

1. Write plain-language steps for calculating a student's final score.
2. Add a rule that rejects scores below 0 or above 100.
3. Describe a loop that processes every product in an inventory list.
4. What should happen if saving a booking fails?
5. What should a system do if a transfer request may have succeeded but its response was lost?

## 12. Self-explanation check

For a process you know, identify its inputs, processing, outputs, conditions, repeated steps, stopping condition, and possible failures.
