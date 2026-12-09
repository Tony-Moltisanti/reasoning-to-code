# Lesson 4 — Abstraction in Greater Depth

## Learning objectives

You should be able to:
- select information relevant to a particular task;
- explain why relevance changes with the question;
- distinguish abstraction from scope;
- identify under-abstraction and over-abstraction;
- understand models and simplified representations;
- revise an abstraction when requirements change.

## 1. Why abstraction is needed

Real situations contain more information than we need for every decision. If we try to consider every detail at once, the problem becomes unnecessarily complicated.

Abstraction helps us focus on the information that matters for the current purpose.

It is not about declaring some information unimportant forever. It is about deciding what matters *for this task*.

## 2. Relevance depends on the question

Suppose a shopping system needs to calculate a cart total.

Relevant information:
- each product's price;
- quantity of each product;
- applicable discounts or taxes, if included in the calculation.

Usually irrelevant to this calculation:
- customer's favourite colour;
- preferred music;
- unrelated profile preferences.

Now change the task to delivering the order. The delivery address becomes essential. The same information can be irrelevant to one task and essential to another.

Always ask: **What decision am I trying to make?** Then identify the information needed to make that decision correctly.

## 3. Under-abstraction and over-abstraction

**Under-abstraction** means retaining too much irrelevant detail. It increases complexity and distracts from the task.

**Over-abstraction** means removing information that is necessary. It can produce an incomplete or misleading model.

**Appropriate abstraction** retains the details needed for the purpose and omits details that do not affect it.

Example: to determine appointment availability, we may need doctor, date, time, slot capacity, and existing reservations. If we omit existing reservations, the abstraction is too aggressive because a necessary condition has been removed.

## 4. Abstraction and scope are related but different

**Scope** defines what is included in the task, project, or investigation.

**Abstraction** selects the relevant detail within that scope.

Example: the scope may be investigating why an order is missing. Abstraction may focus on order identifier, save result, timestamps, and display query while setting aside unrelated customer preferences.

## 5. Models are simplified representations

A model represents selected aspects of a real thing. A map does not include every detail of a city; it includes details useful for navigation. A booking model may represent doctors, slots, patients, and reservations without representing every aspect of the physical clinic.

A model is useful when its simplifications are appropriate for its purpose. A model that leaves out a critical constraint can lead to a bad decision.

## 6. Abstraction and interfaces

A component can hide internal complexity behind a simple interface. For example, another part of a program may call a booking operation without knowing every database detail.

This does not mean the hidden details do not matter. They still matter to the component responsible for the operation and to anyone evaluating its reliability.

## 7. Abstraction changes when requirements change

A detail excluded from one version of a task may become important later.

For example, a basic stock calculation may use received and sold quantities. If the system later needs to handle damaged goods, reserved stock, or stock transfers, those details may become necessary.

Revisit the abstraction whenever the question, requirements, or constraints change.

## 8. Worked example: investigating appointment availability

Question: “Can this doctor be booked at 10:00 on Tuesday?”

Potentially relevant:
- doctor identifier;
- requested date;
- requested time;
- working schedule;
- leave or time off;
- existing reservations;
- slot duration and capacity;
- any booking restrictions.

Usually irrelevant to this specific availability decision:
- doctor's favourite food;
- patient's preferred music;
- unrelated marketing preferences.

If the question changes to “Can the clinic notify the patient?”, contact details and notification preferences become relevant.

## 9. Common mistakes

- Treating relevance as permanent rather than task-dependent.
- Removing a condition because it makes the model more complicated.
- Including every available detail without considering purpose.
- Confusing abstraction with project scope.
- Assuming that a simplified model is automatically accurate.
- Forgetting to revise the model after requirements change.

## 10. Practice prompts

1. What information is relevant to calculating a student's average score?
2. What additional information is needed to notify the student of the result?
3. What information is essential to calculate remaining inventory?
4. If damaged goods must be excluded from sellable stock, how should the model change?

## 11. Self-explanation check

Explain why abstraction is not simply “ignoring details.” Give one example where the same piece of information is irrelevant to one task but essential to another.
