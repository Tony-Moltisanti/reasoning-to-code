# Lesson 5 — Algorithms and Step-by-Step Thinking

## What is an algorithm?

An algorithm is a clear, ordered set of instructions for completing a task or solving a problem. Instructions should be precise enough that the intended process and outcomes are understandable.

A vague instruction such as “process the payment properly” is not a sufficient algorithm. The steps, conditions, and possible outcomes need to be defined.

## Inputs, processing, and outputs

- **Input:** Information supplied to the process, such as an amount or account identifier.
- **Processing:** The operations performed on the information, such as checking a balance or calculating a total.
- **Output:** The result communicated or produced, such as an approval message or updated balance.

For a transfer, an algorithm might receive an amount and account details, validate them, check the available balance, attempt the transfer, and communicate the verified result.

## Conditions and sequence

Conditions determine which path the algorithm follows. For example:
- if a score is at least 50, report “Pass”;
- otherwise, report “Fail”.

The order of steps matters. A system should not report a successful payment or booking before it has verified the relevant operation succeeded.

## Repetition and stopping conditions

An algorithm may repeat steps, such as processing every transaction in a selected batch. Repetition needs a clear stopping condition. “Continue until all transactions in this batch have been processed” is meaningful. “Continue forever” is not.

## Input validation and error handling

An input can be the correct data type and still be invalid. If a product quantity must be greater than zero, `-12` is numeric but violates the rule. The algorithm should reject it and explain the problem, rather than silently changing it or saving it for later correction.

If a server connection fails, the system must not falsely report success. If the request may have reached the server but the response was lost, the system should check the operation's status before retrying, to avoid accidentally performing it twice.

## Correctness and termination

A useful algorithm should produce the intended result for valid inputs and handle invalid or exceptional conditions appropriately. It should also reach a defined end when the task is complete.
