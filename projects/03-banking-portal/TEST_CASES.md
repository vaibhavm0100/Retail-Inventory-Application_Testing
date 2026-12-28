# Banking Portal — Test Case Design

**Status:** Designed for a public demo environment; not executed. Use synthetic values only.

| ID | Scenario | Test data / action | Expected result |
|---|---|---|---|
| BP-001 | Valid login | Use documented demo credentials | User reaches account overview |
| BP-002 | Invalid login | Use an invalid demo password | Login is rejected with a safe error |
| BP-003 | Blank username | Submit login with username empty | Required-field validation appears |
| BP-004 | Logout | Select logout | Session ends and login page appears |
| BP-005 | Account overview | Open account overview | Demo accounts and balances are displayed |
| BP-006 | Transaction list | Open transaction history | Available transactions are displayed |
| BP-007 | Transfer required fields | Submit transfer form with required values missing | Validation prevents invalid submission |
| BP-008 | Invalid amount | Enter non-numeric or invalid amount | Invalid amount is rejected |
| BP-009 | Amount boundary | Check zero / minimum allowed amount as defined by demo | Validation follows documented limits |
| BP-010 | Session behavior | Leave demo session idle if timeout exists | Session is handled safely |

## Execution log

| Test ID | Actual result | Status | Evidence / defect ID |
|---|---|---|---|
| BP-001 to BP-010 | Not executed | Not Run | Add after execution |

## Safety
Never use real banking credentials, account numbers, or personal financial information.
