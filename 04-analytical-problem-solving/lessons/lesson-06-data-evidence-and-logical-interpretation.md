# Lesson 6 — Data, Evidence and Logical Interpretation

## Learning objective
Interpret information carefully and avoid conclusions that the available evidence does not support.

## 1. Data and evidence
Data is recorded information. Evidence is information relevant to a particular claim or investigation question. Data becomes useful evidence when its source, meaning and limitations are understood.

Examples include database records, application logs, payment-provider responses, timestamps, user reports and screenshots.

## 2. Observation versus interpretation
An observation describes what was recorded or seen. An interpretation explains what it might mean.

Example:
- Observation: a payment record is marked “Successful”.
- Unsupported interpretation: the customer definitely received the goods.
- Better interpretation: the payment system recorded success; delivery must be checked separately.

Likewise, a “Failed” status does not by itself prove that no money was deducted. Compare the relevant payment and bank records.

## 3. Correlation versus causation
Correlation means two things occur together or vary in a related way. Causation means one event produces or contributes to another. Correlation alone does not prove causation.

Example: payment failures happen more often on weekends. This is a correlation. Weekend traffic, provider maintenance, server load or network conditions may be hypotheses, but further evidence is needed.

This avoids the **false cause fallacy**: concluding that one event caused another merely because they are associated or occur in sequence.

## 4. Samples and representativeness
A sample is a subset of a larger group. A sample may be large but still unrepresentative if it comes from only one type of user, device, region or situation.

For example, testing 100 customers all using the same device does not establish that the experience works across all devices.

A small number of complaints can reveal a serious issue, but complaints alone may not describe the entire population.

## 5. Fact, assumption, inference and suspicion
- Fact: supported by evidence.
- Assumption: accepted without sufficient proof.
- Inference: a conclusion drawn from evidence; its strength depends on the evidence.
- Suspicion: a possibility that needs investigation.

An audit entry may establish what the system recorded, but not necessarily the real-world identity of the person behind the action.

## Examples
- Weekend failures do not prove weekends cause failures.
- Five students out of 2,000 reporting a problem may not represent all students.
- Fifty complaints among 5,000 orders do not establish exactly fifty technical failures; compare records.
- Three login attempts from an unfamiliar device may justify investigation, but do not by themselves prove account compromise.

## Common mistakes
- Treating correlation as causation.
- Treating a status label as proof of the entire real-world process.
- Generalising from an unrepresentative sample.
- Treating every complaint as a separate confirmed defect.
- Ignoring evidence that does not fit an initial explanation.

## Knowledge-check practice
1. Payment failures are more common on weekends. What can be concluded?
2. Why might 100 test users on one device be an unrepresentative sample?
3. A system shows “Successful”. What additional evidence might be needed to establish that the customer received the service?

## Answer guidance
1. There is an observed association; the cause remains unestablished.
2. The sample does not cover different devices and may not represent the full user population.
3. Check the later stages, such as order, fulfilment or delivery records, depending on the service.
