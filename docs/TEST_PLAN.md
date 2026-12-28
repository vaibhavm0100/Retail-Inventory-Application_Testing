# Test Plan — Retail Inventory Application

## 1. Objective
Validate important retail inventory workflows and identify functional gaps through repeatable manual tests.

## 2. Scope
Use the available application build and requirements to test only workflows that can be accessed. Typical areas to consider:
- Product and inventory records
- Stock quantity updates
- Search and filtering
- Input validation
- Save, edit, and delete operations
- Error and empty-state handling

Confirm which modules exist in the target build before execution; do not mark unsupported features as tested.

## 3. Test approach
- Positive testing: valid inputs and expected user journeys.
- Negative testing: invalid, missing, or inconsistent inputs.
- Boundary Value Analysis: minimum, maximum, and just-outside-limit values where limits are defined.
- Retesting: rerun a failed test after a fix.
- Regression testing: check related workflows after a change.

## 4. Test data
Prepare valid and invalid product names, SKU values, quantities, and category values based on the application's actual validation rules. Do not use production or personal data.

## 5. Entry criteria
- Test environment is accessible.
- Build/version is identified.
- Relevant requirements or expected behavior are available.

## 6. Exit criteria
- Planned test cases have execution results.
- Failed cases have reproducible evidence and defect records.
- Open defects and untested areas are clearly reported.

## 7. Execution summary
The project workbook records 38 test cases: 33 passed and 5 failed. Refer to the workbook for individual case-level results.

## 8. Risks and assumptions
Actual feature availability and validation limits depend on the tested application version. Record assumptions rather than treating them as confirmed requirements.
