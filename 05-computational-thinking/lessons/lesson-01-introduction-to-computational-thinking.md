# Lesson 1 — Introduction to Computational Thinking

## Learning objectives

By the end of this lesson, you should be able to:
- explain computational thinking in your own words;
- distinguish computational thinking from programming;
- name and explain its five central skills;
- recognise why a vague problem statement is not yet a usable solution;
- explain why the order of operations matters.

## 1. Start with the problem, not the code

Imagine someone says: “Build a system that books clinic appointments.”

That sentence describes a goal, but it does not yet tell us how the system should behave. We still need to ask:
- Who is allowed to make a booking?
- What information must the patient provide?
- Which doctors and appointment times can be selected?
- How do we know a time is available?
- Can a patient have two appointments at the same time?
- What happens if another patient chooses the same slot?
- When should the system display or send confirmation?
- What should happen if saving fails?

If we begin coding before answering important questions, we may build something that works for one simple example but fails real requirements.

Computational thinking gives us a disciplined way to move from the broad request to a solution that can be explained and checked.

## 2. Definition

**Computational thinking is a systematic way of understanding problems and developing solutions that can be followed, evaluated, and improved.**

“Systematic” means that we do not rely only on guesses or improvisation. We identify the problem, organise the information, define steps, and check the result.

Computational thinking is not the same as programming:
- Computational thinking helps us reason about the solution.
- Programming expresses instructions in a language that a computer can execute.

A person can design an algorithm on paper without writing PHP. Conversely, a person can write syntactically valid PHP while implementing a poorly reasoned solution.

## 3. The five central skills

### 3.1 Decomposition

Decomposition means breaking a large problem into smaller, meaningful parts.

For a clinic booking system, possible parts include:
- patient information;
- doctor information;
- appointment availability;
- booking and saving;
- confirmation and notifications.

Why it helps: a large problem can feel overwhelming. Smaller responsibilities are easier to understand, discuss, implement, and investigate.

Decomposition is not simply making the longest possible list. The parts should be meaningful and should help clarify responsibilities.

### 3.2 Pattern recognition

Pattern recognition means noticing meaningful similarities or repeated structures.

For example, several system operations may follow this structure:
1. receive information;
2. validate it;
3. process it;
4. save the result;
5. communicate the outcome.

Recognising a repeated structure may help us design a consistent or reusable process.

Caution: similar symptoms do not automatically have the same cause. Two patients reporting a missing appointment is a pattern worth investigating, not proof of one shared defect.

### 3.3 Abstraction

Abstraction means focusing on the information relevant to the current task and setting aside details that do not help answer the current question.

If we are checking whether a doctor is available at a particular time, the doctor, date, time, and existing bookings are relevant. The patient's favourite colour is not relevant to that availability calculation.

Relevance depends on the task. A patient's contact details may be irrelevant to calculating availability but relevant to sending a notification.

### 3.4 Algorithm development

An algorithm is a clear, ordered set of instructions for solving a problem.

A booking algorithm might:
1. receive the requested doctor, date, and time;
2. validate the request;
3. check patient eligibility;
4. check availability;
5. attempt to reserve and save the slot safely;
6. confirm only if saving succeeds;
7. report a clear failure if the operation does not succeed.

The steps must be precise. “Book the appointment properly” is too vague because it leaves important decisions unstated.

### 3.5 Evaluation

Evaluation means examining whether the solution is suitable.

Ask:
- Does it produce the intended result?
- Does it cover all requirements?
- Does it use reasonable time and memory?
- Does it behave reliably when something unusual happens?
- Can another person understand and maintain it?
- Does it respect constraints such as time, resources, and business rules?

A solution should not be considered good merely because it works once.

## 4. Worked example: booking confirmation

Suppose the system checks that a slot appears available, sends a confirmation, and only afterwards tries to save the booking.

What is wrong?

The confirmation claims that the booking succeeded before the system knows whether saving succeeded. If saving fails, the patient receives a false confirmation.

A safer order is:
1. validate the request;
2. attempt to reserve and save the appointment;
3. verify that saving succeeded;
4. send or display confirmation.

This example shows why algorithm development and evaluation are connected. We design the order, then examine whether it produces a truthful outcome.

## 5. Common misunderstandings

- **“Computational thinking means writing code.”** No. It is the reasoning used to understand and organise a solution.
- **“Decomposition means splitting everything into tiny pieces.”** No. The parts must remain meaningful.
- **“A repeated problem proves a common cause.”** No. Repetition is a clue, not proof.
- **“Abstraction means ignoring details.”** More precisely, it means ignoring details irrelevant to the current task while preserving necessary information.
- **“If an algorithm works once, it is correct.”** One successful example does not prove that all important cases are handled.

## 6. How the five skills work together

The skills are not isolated boxes that must always be used in a fixed order. They support one another.

You may decompose a problem, notice a pattern between two components, decide which information matters, design an algorithm, and then discover during evaluation that one component needs to be decomposed further.

That is normal. Problem-solving is often iterative.

## 7. Practice prompts

Try answering these without looking back:
1. A school asks for a system to calculate student results. What questions must be answered before coding?
2. Which parts of the school result problem could be decomposed?
3. What repeated structures might appear when processing many students?
4. Which information is essential for calculating a student's final score?
5. What would you inspect to decide whether the algorithm is reliable?

## 8. Self-explanation check

Complete these sentences in your own words:
- Computational thinking is...
- Programming differs from computational thinking because...
- Decomposition helps because...
- Pattern recognition is useful, but...
- Abstraction should remove..., not...
- An algorithm needs to be evaluated because...

If you can explain the ideas and apply them to a new example, you understand more than the vocabulary alone.
