# Defect Report Template

Use one record per independently reproducible defect.

| Field | Details |
|---|---|
| Defect ID | BUG-001 |
| Title | Short, specific summary |
| Module | [Module name] |
| Build / Environment | [Build, browser, OS] |
| Preconditions | [Required setup] |
| Steps to reproduce | 1. [Step] 2. [Step] 3. [Step] |
| Test data | [Non-sensitive data] |
| Expected result | [Requirement-based expected behavior] |
| Actual result | [Observed behavior] |
| Severity | Critical / High / Medium / Low |
| Priority | P1 / P2 / P3 / P4 |
| Status | New / Assigned / Fixed / Retest / Closed / Reopened |
| Evidence | [Screenshot, recording, or log reference] |
| Reported by | Vaibhav Mane |
| Date | [YYYY-MM-DD] |

## Reporting guidelines
- Keep the title concise and describe the observable failure.
- Include exact reproduction steps and relevant test data.
- Separate severity (impact) from priority (urgency).
- Never invent expected behavior; link it to a requirement or agreed acceptance criterion.
- After a fix, retest the original steps and perform relevant regression checks.
