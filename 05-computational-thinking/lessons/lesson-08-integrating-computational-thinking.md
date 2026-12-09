# Lesson 8 — Integrating Computational Thinking into Complete Solutions

## Learning objectives

You should be able to:
- combine the five central skills in one problem;
- move from a vague requirement to an explicit algorithm;
- identify dependencies and safe sequencing;
- account for validation, failures, and concurrency;
- evaluate and improve a proposed solution;
- explain why computational thinking is iterative.

## 1. The skills work together

Real problems rarely arrive labelled “this is a decomposition problem” or “this is an abstraction problem.” You must decide which reasoning tools are useful.

A complete approach may involve:
- understanding the desired outcome;
- breaking the system into responsibilities;
- identifying repeated structures;
- selecting relevant information;
- writing a precise procedure;
- evaluating the procedure and revising it.

The order can vary as understanding develops. Evaluation may reveal that the decomposition is poor, or new requirements may change what information is relevant.

## 2. Integrated example: clinic appointment booking

### The problem

A clinic wants patients to book appointments online. The system must avoid duplicate bookings, preserve accurate appointment records, and tell patients whether their booking succeeded.

### Step 1: Understand the requirement

Clarify:
- who may book;
- what information is required;
- which doctors and times are bookable;
- what counts as an available slot;
- whether a patient can have overlapping appointments;
- what happens when two requests compete for one slot;
- what the patient should see if saving fails.

A vague requirement creates room for inconsistent assumptions.

### Step 2: Decompose the process

Possible responsibilities:
- receive the request;
- validate patient details;
- validate doctor and time;
- check eligibility;
- check availability;
- reserve and save;
- communicate the outcome.

### Step 3: Identify dependencies

The booking operation depends on valid patient information, a valid doctor, a valid time, and the current reservation state.

The notification depends on the actual booking outcome. It should not invent or assume success.

### Step 4: Recognise patterns

The system may use a repeated pattern of receive, validate, process, save, and report. This can guide consistent handling, but the rules for each data type must still be respected.

### Step 5: Apply abstraction

For deciding whether a slot can be booked, focus on the patient, doctor, date, time, schedule, restrictions, and existing reservations. Exclude details that do not affect this decision.

If the task changes to notifying the patient, contact information and communication preferences become relevant.

### Step 6: Develop an algorithm

A simplified algorithm:

```text
RECEIVE booking request

VALIDATE required patient and appointment details

IF the request is invalid
    REPORT the validation problem
    STOP
END IF

CHECK patient eligibility

IF the patient is not eligible
    REPORT that booking is not permitted
    STOP
END IF

ATTEMPT to reserve and save the requested slot safely

IF the reservation and save succeed
    CONFIRM the booking
ELSE
    REPORT that the booking was not completed
END IF
```

This is a conceptual procedure, not executable code. The exact rules and data operations must be defined for the real system.

### Step 7: Evaluate the algorithm

Ask:
- Does it validate every required field?
- Does it check all booking rules?
- Does it protect the final save against simultaneous requests?
- Does it avoid confirmation before success?
- Does it explain failures accurately?
- Does it preserve existing appointment records?
- Can the process be understood and maintained?

### Step 8: Improve and re-evaluate

Suppose a test reveals that two patients can still claim one slot. Revisit the algorithm and the implementation of the final reservation. A preliminary availability check is not enough. The final operation needs suitable transaction and database protection.

After improving it, check both:
- the original defect is prevented;
- legitimate bookings still work.

A correction that prevents duplicates by blocking every booking is not an acceptable solution.

## 3. Why computational thinking is iterative

Problem-solving is not always a straight line. New evidence can change what you know. A new requirement can make previously irrelevant information important. Evaluation can reveal that a step is missing or a component has too many responsibilities.

Returning to an earlier step is not failure. It is how a solution becomes more accurate.

## 4. From algorithm to PHP

Once the procedure is clear, it can be expressed in PHP. The language supplies syntax and executable structures, but it does not automatically supply good reasoning.

A programmer must still decide:
- what the inputs are;
- which conditions apply;
- what order operations should follow;
- how invalid inputs are handled;
- what happens when a dependency fails;
- how to avoid unintended side effects.

That is why Milestone 6 builds on this milestone rather than replacing it.

## 5. How this supports future software testing

When you later begin dedicated testing:
- decomposition helps identify features and test areas;
- pattern recognition helps identify repeated behaviours and recurring defects;
- abstraction helps select the relevant requirements and data;
- algorithms help write precise test procedures;
- evaluation helps compare expected and actual results and assess risk.

These are foundations, not a substitute for the specific testing techniques taught in Milestones 7 and 8.

## 6. Common mistakes

- Applying the five skills as labels without using them to reason.
- Treating the first algorithm as final.
- Assuming a preliminary check guarantees a later operation will succeed.
- Forgetting to evaluate failure paths.
- Fixing one defect while breaking a legitimate workflow.
- Translating vague requirements into code without clarifying them.
- Assuming computational thinking ends once code is written.

## 7. Practice prompts

1. Decompose an e-commerce checkout process.
2. Identify two dependencies in that process.
3. Give an example of a repeated pattern in order handling.
4. Decide which information is relevant to calculating shipping cost.
5. Write a short algorithm for handling an invalid payment amount.
6. Identify two edge cases for an inventory adjustment.
7. Explain how you would evaluate a correction to a duplicate-order defect.

## 8. Final self-explanation

Choose a system you understand: clinic booking, banking simulation, school management, inventory, or e-commerce.

Explain the problem, decomposition, patterns, abstraction, algorithm, and evaluation. Include at least one invalid input, one boundary case, and one failure condition. If you can do this independently, you are using computational thinking rather than simply recalling definitions.
