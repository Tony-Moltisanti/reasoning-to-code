# Lesson 2 — Decomposition in Greater Depth

## Breaking a system into parts

Decomposition means dividing a complex problem or system into smaller, understandable components. A clinic booking system, for example, may include patient management, doctor management, appointment scheduling, notifications, and payment.

Each component should have a clear responsibility. Separating responsibilities makes it easier to understand what each part does and to investigate problems.

## Responsibilities, dependencies, and sequence

These ideas are related but different:

- **Responsibility:** The job assigned to a component.
- **Dependency:** A relationship in which one component needs information or a service from another.
- **Sequence:** The order in which operations happen.

For example, a booking component may depend on doctor availability information. The booking process also has a sequence: collect details, validate them, check availability, save the booking, then confirm.

## Hierarchical decomposition

A large component can be broken down further. “Appointment scheduling” might contain:
- receive appointment request;
- validate patient and appointment details;
- check the requested slot;
- attempt to reserve and save the slot;
- communicate the result.

This creates a hierarchy from major system areas to responsibilities and then to tasks.

## Avoiding poor decomposition

- **Under-decomposition:** Keeping a large, complicated task as one vague unit.
- **Over-decomposition:** Splitting work into so many tiny pieces that the structure becomes harder to understand.
- **Appropriate decomposition:** Choosing parts that are meaningful, manageable, and have clear responsibilities.

The goal is clarity, not the maximum possible number of components.

## Knowledge-check concepts

A banking system can be divided into customer registration, account management, transfers, and transaction history. If the transfer component needs account information from account management, that is a dependency. It is not itself decomposition or sequence.
