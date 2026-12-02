# Lesson 8 — Integrated Analytical Problem-Solving

## Learning objective
Combine all Milestone 4 skills to investigate complex, connected problems.

## 1. Integrated problem-solving
Real problems rarely arrive neatly separated. An investigator may need to understand symptoms, distinguish facts from assumptions, generate hypotheses, gather evidence, prioritise risk, plan dependencies, account for constraints, compare solutions and verify results.

## 2. Clinic booking scenario
A clinic reports:
- Some patients receive confirmation messages but their bookings are missing from the database.
- Some appointment slots are assigned to two patients.
- Some appointments disappear after confirmation.

Known facts may include the messages sent, the current database state and the reported duplicate slots. Unknowns include why records are missing, why duplicates occur, whether the symptoms share a cause and whether confirmation happens before or after a successful save.

Decompose the system into booking request, slot availability, database saving and confirmation messaging. Compare logs, database records, request records, error reports and timestamps.

Example timestamps:
- Booking request: 10:00.
- Confirmation email: 10:01.
- Database save failure: 10:02.

This sequence may suggest that confirmation is not correctly dependent on a successful save. It is a lead to investigate, not proof by itself; verify the meaning and reliability of the timestamps and trace the actual process.

## 3. Related symptoms do not prove a shared cause
Two patients occasionally receive the same slot, while confirmation messages sometimes precede completion of database saving. Incorrect coordination between booking and database processes is a reasonable hypothesis. The next step is to investigate both problems, examine their technical relationship and determine whether they share an underlying cause.

Do not immediately declare one defect responsible for both. Investigate each symptom and compare transaction logs, timestamps, database operations and concurrent slot-reservation behaviour.

## 4. Root causes and contributing factors
A root cause is an underlying reason a problem occurs. A contributing factor makes the problem more likely or worsens its consequences.

Example: an order is processed twice.
- Possible root cause: repeated purchase requests are treated as separate orders instead of being recognised as retries of the same request.
- Contributing factor: the interface gives no indication that the first request is still processing, encouraging another click.

Changing the button display may reduce repeat clicks, but it does not necessarily make the transaction process safe.

## 5. Verification and regression
After a correction:
- Reproduce the original scenario and check that it no longer fails.
- Check expected behaviour in normal conditions.
- Check failure and boundary conditions.
- Check related functionality.
- Investigate any new problem and determine whether the correction caused it.

If a clinic correction prevents duplicate bookings but also prevents patients from booking genuinely available slots, do not declare complete success. Investigate the new failure and adjust the correction while preserving duplicate-booking protection.

Regression checking verifies that previously working functionality still works after a change.

## 6. Integrated e-commerce example
An e-commerce system reports duplicate charges, missing order confirmation emails and emails sent for orders that were not saved. Investigate each issue, distinguish facts from assumptions, examine whether payment, order saving and email processes are connected, prioritise financial risk, plan work according to dependencies and verify corrections.

Do not assume all symptoms share one cause. A payment can succeed while order saving fails; an email can be sent too early; duplicate requests may be processed more than once. Trace the actual sequence and evidence.

## Integrated workflow
1. State the problem and its observable symptoms.
2. Separate known facts, assumptions and unknowns.
3. Break the process into components and stages.
4. Generate multiple hypotheses.
5. Gather and compare evidence.
6. Determine whether symptoms are related or independent.
7. Assess severity, probability, impact, scope and urgency.
8. Identify constraints and temporary safeguards.
9. Plan investigation and correction steps in dependency order.
10. Compare solutions and unintended consequences.
11. Implement an appropriate correction.
12. Verify the original defect and check for regression.
13. Document the result and any remaining uncertainty.

## Knowledge-check practice
1. Two defects may involve coordination between booking and database processes. What should the investigator do before claiming they share one cause?
2. A formula correction fixes most but not all grade errors. What does the remaining error require?
3. Why is implementing a correction not enough?
4. A duplicate-order problem is reduced by a warning, but repeated requests can still create duplicate orders. What remains unresolved?

## Answer guidance
1. Investigate both defects and examine evidence of their technical relationship.
2. Investigate remaining errors and possible contributing factors or separate defects.
3. Verification is needed to show the correction works and has not broken other behaviour.
4. The underlying request-processing defect remains; the warning is only a partial workaround.
