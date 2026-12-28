# Home Service Booking — Test Case Design

**Status:** Designed test cases; not executed. Expected results must be aligned with the chosen application's requirements.

| ID | Scenario | Test data / action | Expected result |
|---|---|---|---|
| SB-001 | Browse categories | Open service category list | Available categories are displayed |
| SB-002 | Select service | Choose a listed service | Correct service details are displayed |
| SB-003 | Available slot | Select an available appointment slot | Slot is selected and reflected in summary |
| SB-004 | Unavailable slot | Attempt to select an unavailable slot | Booking is prevented |
| SB-005 | Missing contact | Submit booking without required contact details | Required-field validation appears |
| SB-006 | Invalid phone | Enter invalid phone format | Invalid value is rejected |
| SB-007 | Missing address | Leave required address blank | Address validation appears |
| SB-008 | Booking summary | Review selected service, slot, and address | Summary matches selected values |
| SB-009 | Confirmation | Submit valid demo booking | Confirmation reference/message appears |
| SB-010 | Cancellation | Cancel a permitted demo booking | Cancellation follows displayed policy |
| SB-011 | Double submission | Submit booking once and inspect confirmation | Duplicate booking is not created |
| SB-012 | Responsive layout | Review mobile and desktop widths | Core controls remain usable |

## Execution log

| Test ID | Actual result | Status | Evidence / defect ID |
|---|---|---|---|
| SB-001 to SB-012 | Not executed | Not Run | Add after execution |
