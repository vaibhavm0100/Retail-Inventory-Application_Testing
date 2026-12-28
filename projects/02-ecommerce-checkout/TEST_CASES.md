# E-commerce Checkout — Test Case Design

**Status:** Designed test cases; not executed. Confirm each expected result against the selected demo application's current requirements.

| ID | Scenario | Test data / action | Expected result |
|---|---|---|---|
| EC-001 | Add product to cart | Select an available product and add it | Product appears in cart |
| EC-002 | Update quantity | Change cart quantity to a valid value | Cart quantity and subtotal update correctly |
| EC-003 | Remove product | Remove an item from cart | Item is removed and totals recalculate |
| EC-004 | Empty cart | Remove all cart items | Empty-cart state is displayed |
| EC-005 | Required email | Submit checkout with email blank | Required-field validation is displayed |
| EC-006 | Invalid email | Enter malformed email | Invalid email is rejected |
| EC-007 | Required address | Leave required address fields blank | Relevant validation is displayed |
| EC-008 | Coupon format | Apply invalid coupon text | Coupon is rejected with a clear message |
| EC-009 | Coupon boundary | Test minimum/maximum eligible order value if defined | Eligibility follows documented threshold |
| EC-010 | Order review | Review subtotal, shipping, tax, and total | Total matches the application's documented calculation |
| EC-011 | Double submit | Activate place-order once, then check confirmation | One order confirmation is produced |
| EC-012 | Session timeout | Let checkout session expire if supported | User receives safe recovery or re-login behavior |

## Execution log

| Test ID | Actual result | Status | Evidence / defect ID |
|---|---|---|---|
| EC-001 to EC-012 | Not executed | Not Run | Add after execution |

## Notes
Do not invent coupon rules, tax rates, or shipping calculations. Capture the application's observed behavior and compare it with its published requirements.
