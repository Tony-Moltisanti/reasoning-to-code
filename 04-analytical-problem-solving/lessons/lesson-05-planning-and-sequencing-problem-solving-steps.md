# Lesson 5 — Planning and Sequencing Problem-Solving Steps

## Learning objective
Plan investigations and arrange actions in an order that respects dependencies.

## 1. Planning versus sequencing
- **Planning** identifies what needs to be done, why and with what resources.
- **Sequencing** determines the order in which actions should happen.

A good plan can still fail if its actions are performed in the wrong order.

## 2. Dependencies
An action depends on another when it needs the earlier action's successful result.

Example: A confirmation email depends on a booking being successfully saved. The system should not send a successful confirmation before it knows the save succeeded.

A safe high-level sequence is:
1. Receive the booking request.
2. Validate the details.
3. Check availability.
4. Save the appointment.
5. Confirm the save succeeded.
6. Send the confirmation.

If saving fails, the system should not report a successful booking.

## 3. Sequential and parallel investigation
Some investigation steps can happen in parallel when they do not depend on each other. Other steps must wait for information or results from earlier steps. Distinguish parallel work from dependent actions.

## 4. Investigation paths can change
A plan should respond to evidence. If evidence weakens the original hypothesis, change direction. Do not keep investigating an explanation simply because it was the first one proposed.

Different causes can produce the same symptom. A payment deducted but shown as failed might involve payment-provider response, application state update, network interruption or delayed confirmation.

## 5. Observation, failure point and underlying cause
Keep separate:
- What was observed.
- Where the process appears to fail.
- Why that failure occurs.

These are related but different questions.

## Common mistakes
- Sending confirmation before successful saving.
- Assuming all investigation steps must be sequential.
- Treating a first hypothesis as fixed.
- Confusing the place where an error appears with the deeper cause.

## Knowledge-check practice
1. Why should an email confirmation depend on a successful order save?
2. When can two investigation activities happen in parallel?
3. What should an investigator do when new evidence contradicts the original hypothesis?

## Answer guidance
1. Otherwise, the customer may be told an order exists when it was never saved.
2. When neither activity requires the other's result and they can be performed independently.
3. Revise the investigation direction and test explanations that fit the new evidence.
