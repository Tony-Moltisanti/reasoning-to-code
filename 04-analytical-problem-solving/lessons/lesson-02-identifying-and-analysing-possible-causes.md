# Lesson 2 — Identifying and Analysing Possible Causes

## Learning objective
Generate and investigate possible explanations without prematurely deciding which one is correct.

## 1. Possible cause, hypothesis and confirmed cause
A **possible cause** is an explanation that could account for a problem. A **hypothesis** is a proposed explanation that can be investigated. A **confirmed cause** is supported by sufficient evidence.

Do not treat a hypothesis as a finding.

## 2. Generate more than one explanation
A missing confirmation email could involve:
- The application not requesting an email.
- The email request failing.
- A notification service being unavailable.
- An email provider rejecting or delaying delivery.
- An incorrect email address.

These possibilities belong to different parts of a process. Investigate them rather than blaming the first component that comes to mind.

## 3. Use evidence to support or eliminate hypotheses
Useful evidence may include application logs, service responses, database records, message queues, timestamps, error reports and reproducible behaviour. Evidence can support one hypothesis, weaken another or show that more investigation is needed.

If no hypothesis is supported, continue investigating. Do not force a conclusion just to finish.

## 4. Multiple and contributing causes
A problem can have:
- One main underlying cause.
- Several contributing factors.
- Several independent defects that produce similar symptoms.
- A chain of failures across connected components.

For example, an order may be saved by one process and an email sent by another. The investigation should trace the request through both processes to locate the failure and determine the deeper reason.

## 5. Failure point versus underlying cause
The component where an error appears is not necessarily the root cause. A database error may be triggered by invalid input, a timing problem, a connection failure or an application defect. Identify the failure point, then investigate why it occurred.

## Examples
- Login failure: check credentials, account state, authentication service, network and server response.
- Stock inconsistency: compare inventory updates, order processing and concurrent purchases.
- Duplicate withdrawal: inspect repeated requests, transaction identifiers and processing rules.
- Incorrect school grade: examine the formula, source data, score formats and weighting rules.

## Common mistakes
- Investigating only one explanation.
- Blaming the component nearest to the visible error.
- Assuming two symptoms have the same cause because they occur together.
- Stopping when one contributing factor is found, even though errors remain.

## Knowledge-check practice
1. A confirmation email is missing. Name several possible causes before deciding.
2. Logs show a database operation failed. Does that alone prove the database software is defective?
3. If correcting a formula fixes most but not all incorrect grades, what should happen next?

## Answer guidance
1. Check application request, notification service, provider response, delivery status and address data.
2. No. The failure may have been caused by input, timing, connectivity or an upstream process.
3. Investigate remaining errors and determine whether other contributing factors or separate defects exist.
