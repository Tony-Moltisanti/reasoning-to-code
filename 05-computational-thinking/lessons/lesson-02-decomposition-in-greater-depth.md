# Lesson 2 — Decomposition in Greater Depth

## Learning objectives

You should be able to:
- break a system into meaningful components;
- give each component a clear responsibility;
- distinguish responsibility, dependency, and sequence;
- understand hierarchical decomposition;
- recognise under-decomposition and over-decomposition;
- use decomposition to investigate a problem.

## 1. Why complex problems need structure

A system often performs many different jobs. If we describe all of them as one giant task, it becomes difficult to understand what happens, where information comes from, and where a failure may occur.

Decomposition reduces this mental load by separating a whole into parts that can be examined individually.

Consider a banking application. Its broad purpose may be to let customers manage money, but that purpose includes different responsibilities:
- registering customers;
- managing accounts;
- transferring funds;
- recording transaction history;
- notifying customers.

These are related parts of one system, not five unrelated systems.

## 2. Choose meaningful components

A good component has a clear purpose. Ask:
- What job does this component perform?
- What information does it need?
- What information or result does it provide?
- Which other components does it rely on?
- What should not be its responsibility?

For example, a notification component communicates an outcome. It should not independently decide whether a bank transfer is financially valid. That decision belongs to the transfer or account rules. Clear responsibilities reduce confusion.

## 3. Three concepts that must not be confused

### Responsibility
The job a component is meant to perform.

Example: the account management component maintains account information.

### Dependency
A relationship in which one component needs something from another.

Example: the transfer component needs account information to determine whether a transfer can be attempted.

A dependency does not necessarily mean the two components are the same or that one owns the other's responsibility.

### Sequence
The order in which operations happen.

Example: validate a transfer request, check account conditions, process the transfer, record the outcome, then notify the customer.

A dependency may influence sequence, but the concepts are different. A component can depend on another component's data without every operation being a simple one-after-another process.

## 4. Hierarchical decomposition

Decomposition can happen at several levels.

Example:

**Appointment scheduling**
- receive a booking request;
- validate request details;
- check patient eligibility;
- check slot availability;
- reserve and save the slot;
- communicate the outcome.

The “validate request details” task can be broken down further:
- check required fields;
- check date format;
- check that the date is permitted;
- check that the selected doctor exists.

This creates a hierarchy: system area, responsibility, then smaller tasks.

Do not keep decomposing automatically. Stop when the parts are clear enough to understand, assign, implement, or investigate.

## 5. Under-decomposition and over-decomposition

**Under-decomposition** occurs when a complex task remains too broad.

Example: “Handle all banking operations.” This hides many distinct rules and responsibilities.

**Over-decomposition** occurs when the task is split into so many tiny pieces that the structure becomes harder to follow.

Example: making a separate system component for every single arithmetic operation, even when those operations belong together in one coherent responsibility.

**Appropriate decomposition** produces parts that are understandable and manageable while preserving the overall purpose.

## 6. Worked example: investigating a missing order

An online shop reports that some customers cannot see orders after checkout.

Instead of treating “checkout is broken” as one undivided problem, decompose the process:
1. customer submits order;
2. application validates order;
3. payment is attempted or confirmed;
4. order is saved;
5. confirmation is generated;
6. order appears in the customer's history.

Now ask where the observed failure occurs. Is the order absent from storage, or is it stored but not displayed? Those are different problem areas and may have different causes.

Decomposition helps isolate the area to investigate. It does not by itself prove the root cause.

## 7. Common mistakes

- Treating every component as independent when it has dependencies.
- Confusing a component's responsibility with the order in which it runs.
- Splitting a system according to screens only, even when responsibilities cross screens.
- Creating components with overlapping or unclear responsibilities.
- Assuming that a failure in one component automatically means that component caused the problem.
- Forgetting to check how the parts work together after examining them separately.

## 8. Practice prompts

1. Decompose a school management system into meaningful areas.
2. Identify one dependency between student records and examination results.
3. Describe a sequence for recording a student's result.
4. Give an example of under-decomposition in an inventory system.
5. Give an example of over-decomposition in a simple task.

## 9. Self-explanation check

Explain the difference between:
- a component and a task;
- responsibility and dependency;
- dependency and sequence;
- under-decomposition and over-decomposition.

A strong explanation includes an example, not just a definition.
