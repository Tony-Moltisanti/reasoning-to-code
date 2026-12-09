# Lesson 4 — Abstraction in Greater Depth

## Focusing on what matters

Abstraction means concentrating on information relevant to the task while setting aside details that do not help solve it.

Relevance depends on the question being answered. To calculate a shopping cart total, product prices and quantities matter. A customer's favourite colour does not. For a delivery task, however, the delivery address becomes relevant.

## Appropriate abstraction

- **Under-abstraction:** Keeping too many irrelevant details, making the problem unnecessarily complicated.
- **Over-abstraction:** Removing information that is actually needed.
- **Appropriate abstraction:** Keeping the information needed for the current task and excluding what is not needed.

Abstraction does not mean ignoring inconvenient requirements or hiding important risks.

## Complexity abstraction and interfaces

A component can provide a simple interface while hiding internal implementation details. A caller may request that an appointment be booked without needing to know every internal database operation. The hidden details still matter to the component that performs them.

## Models and scope

A model is a simplified representation of something. It does not need to include every detail of reality; it needs to include the details relevant to the purpose of the model.

Scope describes what is included in the work or investigation. Abstraction is the process of selecting relevant detail within that scope. They are related but not identical.

## Abstraction can change

If requirements change, information previously irrelevant may become important. Revisit the abstraction when the task changes.

## Knowledge-check concepts

For appointment availability, doctor, date, time, and existing bookings are relevant. Unrelated profile details can usually be excluded from that particular calculation.
