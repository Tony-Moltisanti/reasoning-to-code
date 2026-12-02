# Milestone 4 — Answer Key and Explanations

## Final assessment answer key

| Question | Correct answer | Reason |
|---|---|---|
| 1 | B | The evidence establishes an inconsistent transfer outcome, not the underlying cause. |
| 2 | C | Weekend timing is correlated with failures, but correlation alone does not prove causation. |
| 3 | B | Remaining errors need investigation; the formula may not be the only factor. |
| 4 | B | Making repeated requests safe addresses the underlying processing behaviour better than relying only on customer warnings. |
| 5 | B | A correction must be checked for unintended consequences while preserving the original protection. |
| 6 | B | Priority should consider severity, probability, financial impact, scope and urgency, not convenience or frequency alone. |
| 7 | B | Confirmation must depend on successful saving; otherwise the system can report a booking that does not exist. |
| 8 | C | Complaints are useful evidence, but they must be compared with records before counting confirmed failures. |
| 9 | B | A proportionate safeguard can reduce immediate exposure while investigation and permanent correction continue. |
| 10 | B | This combines evidence gathering, cause analysis, risk assessment, sequencing, solution evaluation and verification. |

## Detailed reasoning patterns

### Q1 — Incomplete transfer
A debit and a success message do not prove that the recipient was credited. The known facts show an inconsistent or incomplete outcome. The cause remains unknown and must be investigated.

### Q2 — Weekend failures
The timing establishes an association, not causation. Traffic, provider maintenance, server load and network conditions are possible hypotheses, not established explanations.

### Q3 — Remaining grade errors
The formula correction fixed most errors, but the remaining failures show that the investigation is not finished. Inconsistent score formats may be a contributing factor or separate defect.

### Q4 — Duplicate transfers
A warning is a workaround that depends on customer behaviour. A robust transaction process should recognise retries and prevent unintended duplicate effects. The relevant software concept is idempotency: repeating the same request should not create additional unintended effects.

### Q5 — Booking correction creates another problem
A correction is not successful overall if it prevents legitimate bookings. Investigate whether the correction introduced the new failure and adjust it while retaining duplicate-slot protection.

### Q6 — Competing defects
The search outage has broad impact; duplicate charges create direct financial harm even if infrequent. Assess the full risk rather than choosing the easiest or most frequently reported defect automatically.

### Q7 — Confirmation sequencing
The email depends on successful appointment saving. The process must establish that saving succeeded before sending a successful confirmation.

### Q8 — Complaints and actual failures
A complaint is a report and a source of evidence. It does not automatically correspond to one unique technical failure. Compare complaints with order records, email logs and timestamps.

### Q9 — Temporary safeguards
A low frequency does not erase serious impact. A temporary safeguard can reduce risk while investigation continues. It should be proportionate and should not replace the permanent correction.

### Q10 — Integrated analysis
The strongest approach is to trace payment and order-saving processes, establish the failure mechanism, assess financial exposure, choose a correction that handles failed saving correctly, and verify both the original behaviour and related functionality.

## Important distinctions to retain
- Symptom versus cause.
- Possible cause versus confirmed cause.
- Root cause versus contributing factor.
- Fact versus assumption versus unknown.
- Observation versus interpretation.
- Correlation versus causation.
- Severity versus priority.
- Workaround versus durable correction.
- Planning versus sequencing.
- Temporary safeguard versus permanent correction.
- Implementation versus verification.
- Original defect checking versus regression checking.
