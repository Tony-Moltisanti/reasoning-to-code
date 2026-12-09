# Lesson 3 — Pattern Recognition in Greater Depth

## Learning objectives

You should be able to:
- identify repeated structures and meaningful similarities;
- distinguish a useful pattern from superficial resemblance;
- explain why patterns do not automatically prove causes;
- use patterns to develop cautious generalisations;
- recognise patterns at different levels of a system.

## 1. What counts as a pattern?

A pattern is a meaningful repetition or similarity. It may appear in steps, data, behaviour, events, or problem structures.

Examples:
- every order follows receive, validate, save, and confirm;
- several patients encounter an error after choosing the same appointment type;
- every monthly report uses the same calculation rules;
- a group of failed requests occurs when an external service is unavailable.

Patterns can help us predict what may happen, organise work, and identify where to investigate.

## 2. Repeated process structures

Suppose a system handles patients, doctors, and appointments. Each operation may receive data, validate it, perform a task, save a result, and report an outcome.

The repeated structure may suggest a common approach to validation or error handling.

However, do not assume that every operation has identical rules. A patient record and a payment may both be validated, but the information and consequences are different.

A good pattern captures what is genuinely shared while preserving what is unique.

## 3. Similarity is not identity

Two situations can look alike but differ in important ways.

Example:
- Patient A cannot see an appointment because the appointment was never saved.
- Patient B cannot see an appointment because a display filter hides it.

Both report “my appointment disappeared.” The symptom is similar, but the underlying problem may be different.

The correct reasoning is:
1. record the repeated symptom;
2. identify what is genuinely common;
3. compare evidence from each case;
4. test whether one explanation accounts for all cases;
5. keep separate explanations if the evidence requires them.

## 4. Pattern recognition does not prove causation

If two events happen together, one does not automatically cause the other.

Example: payment failures increase on weekends. This is a pattern or correlation. Possible explanations include higher traffic, a scheduled maintenance window, different payment behaviour, or a coincidental change. The observation alone does not establish which explanation is correct.

To investigate causation, seek evidence that connects the suspected cause to the outcome. Compare timing, logs, affected services, and cases where the suspected cause is absent.

## 5. Patterns at different levels

- **Instruction level:** repeated steps in an algorithm.
- **Process level:** recurring business workflows.
- **Behaviour level:** repeated system responses under similar conditions.
- **Data level:** repeated values, distributions, or changes.
- **Problem level:** similar failure reports or symptoms.

Different levels may reveal different insights. A pattern in user reports may point toward an area to investigate, while a pattern in application logs may reveal a repeated technical condition.

## 6. Generalisation: useful but limited

A generalisation is a broader statement based on observed examples.

If many order types use the same validation sequence, we might generalise that they share a validation structure. But we should check whether unusual order types have additional rules.

A generalisation becomes risky when:
- the examples are too few;
- the examples are not representative;
- important exceptions are ignored;
- a superficial similarity is treated as meaningful;
- the conclusion is stronger than the evidence.

## 7. Worked example: repeated failed transfers

Suppose several customers report that transfers fail after they press “Confirm.”

Do not immediately conclude that the confirmation button is defective. Compare:
- whether all customers use the same payment route;
- whether failures occur at the same processing stage;
- whether the server records the requests;
- whether balances or transaction records change;
- whether failures occur at particular times;
- whether successful transfers share any relevant conditions.

The pattern guides the investigation. Evidence determines which explanation survives.

## 8. Common mistakes

- Treating two similar symptoms as proof of one cause.
- Assuming that every repeated process should use identical rules.
- Generalising from a small or biased sample.
- Ignoring exceptions because they do not fit the first explanation.
- Confusing coincidence, correlation, and causation.
- Looking for patterns only in failures and ignoring normal cases that could provide useful comparisons.

## 9. Practice prompts

1. An inventory system repeatedly receives, validates, and saves stock updates. What is the pattern?
2. Two users report slow pages. What evidence would you need before claiming the cause is the same?
3. A school sees more failed logins during exam week. What possible explanations should be considered?
4. Give an example of a useful generalisation and an exception that could invalidate it.

## 10. Self-explanation check

Finish these statements:
- A pattern is useful because...
- Similar symptoms do not prove...
- Correlation means..., whereas causation means...
- A generalisation should be checked against...
