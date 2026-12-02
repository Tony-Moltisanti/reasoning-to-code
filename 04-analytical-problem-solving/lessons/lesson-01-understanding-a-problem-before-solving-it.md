# Lesson 1 — Understanding a Problem Before Solving It

## Learning objective
Learn to describe a problem accurately before choosing a solution.

## 1. Known facts, assumptions and unknowns
- **Known fact:** supported by available evidence.
- **Assumption:** treated as true without enough confirmation.
- **Unknown:** not yet established.

Do not turn an assumption into a fact simply because it sounds plausible.

Example: A patient says an appointment disappeared.
- Known: the patient reports that the appointment is missing.
- Known, if verified: the database currently contains no appointment record.
- Unknown: why the record is missing.
- Assumption: a staff member deleted it. This requires evidence.

## 2. Symptoms versus causes
A symptom is what can be observed. A cause explains why it happened. A symptom does not automatically reveal its cause.

Examples:
- Symptom: a booking button does nothing.
- Possible causes: browser-side error, failed request, server rejection, network issue or disabled control.
- The cause must be investigated.

## 3. Decomposition
Problem decomposition means dividing a complicated problem into smaller questions or parts. For a clinic booking problem, examine:
- Booking request and input validation.
- Appointment-slot availability.
- Saving the appointment.
- Sending confirmation.
- Displaying the saved booking.

Breaking the problem down makes it easier to locate where behaviour becomes incorrect.

## 4. Fault isolation and root-cause thinking
Fault isolation narrows down the component or stage where a failure occurs. Root-cause analysis investigates the deeper reason that failure occurs. Identifying where a failure appears is useful, but it may not yet explain why it happened.

The 5 Whys can help explore a chain of causes, but it is a guide rather than a rule. Each proposed answer still needs evidence.

## 5. Evidence before conclusion
An audit record may show what the system recorded. It does not necessarily prove which person physically performed an action. Interpret records within their limits.

### Example: clinic appointment discrepancy
A patient has a screenshot showing a confirmed appointment. The current system has no booking record, and the slot has been reassigned.
- Established: the screenshot exists; the current booking state can be checked; the slot is now assigned elsewhere.
- Unknown: why the booking is missing; whether it was saved and later changed; whether the screenshot reflects a completed transaction.
- Next step: compare the database, booking history, audit trail, request logs and timestamps.

## Common mistakes
- Jumping from symptom directly to one cause.
- Treating a plausible explanation as confirmed.
- Confusing where a failure was noticed with its underlying cause.
- Assuming an audit record proves more than it actually records.

## Knowledge-check practice
1. A booking confirmation exists, but the appointment is missing from the current database. What is known and what remains unknown?
2. A login fails. Is “the password is wrong” a fact before it is checked?
3. Why should a complicated booking problem be divided into smaller processes?

## Answer guidance
1. The confirmation and current database state may be established; the reason for the discrepancy is unknown.
2. No. It is one possible explanation until evidence confirms it.
3. Decomposition helps isolate the failing stage and investigate each part systematically.
