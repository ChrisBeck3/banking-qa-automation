# Banking QA Automation — Defect Report

## 1. Defect Overview

| Field | Details |
|---|---|
| Defect ID | BUG-001 |
| Title | Full balance withdrawal incorrectly rejected |
| Date Identified | November 28, 2026 |
| Application | Banking QA Automation |
| Component | BankAccount.java |
| Method | withdraw() |
| Severity | High |
| Priority | High |
| Status | Resolved |
| Detection Method | Automated Unit Testing |
| Related Test Case | TC-009 |
| Test Method | fullWithdrawal() |
| Defect Origin | Intentionally introduced for QA validation |

## 2. Defect Description

The banking application incorrectly rejects a withdrawal
when the requested amount equals the available account
balance.

This prevents an account holder from withdrawing their
entire available balance, even though sufficient funds
are present.

## 3. Preconditions

- The banking application is available.
- An account is initialized with 50,000 cents ($500).
- The JUnit automated test suite is configured.
- The defective withdrawal condition is present.

## 4. Steps to Reproduce

1. Open BankAccount.java.
2. Locate the withdraw() method.
3. Initialize an account with 50,000 cents.
4. Attempt to withdraw 50,000 cents.
5. Execute the automated test suite using mvn clean test.
6. Observe the fullWithdrawal() test result.

## 5. Expected vs. Actual Results

| Expected Result | Actual Result |
|---|---|
| Withdrawal completes successfully. | Withdrawal is rejected. |
| Account balance becomes 0. | Account balance is not reduced. |
| No exception is thrown. | IllegalArgumentException is thrown. |

## 6. Defect Evidence

The automated test suite produced the following results
while the intentionally introduced defect was present:

    Tests run: 12
    Failures: 0
    Errors: 1
    Skipped: 0
    BUILD FAILURE

Affected test:

    BankAccountTest.fullWithdrawal

Exception:

    IllegalArgumentException: Insufficient funds

## 7. Root Cause Analysis

The withdrawal validation condition incorrectly used
the greater-than-or-equal-to operator (>=).

Defective code:

```java
if (amount >= balance)
    throw new IllegalArgumentException("Insufficient funds");
```

This condition rejects withdrawals that exceed the
available balance as well as withdrawals that equal it.

Only withdrawals exceeding the available balance
should be rejected by this condition.

## 8. Defect Resolution

The comparison operator was changed from greater-than-
or-equal-to (>=) to greater-than (>).

Corrected code:

```java
if (amount > balance)
    throw new IllegalArgumentException("Insufficient funds");
```

This allows account holders to withdraw their full
available balance while continuing to reject withdrawals
that exceed available funds.

## 9. Regression Testing

Following the correction, the automated test suite was
executed to verify that the defect was resolved and
existing banking functionality remained operational.

The expanded test suite was subsequently executed on
December 2, 2026.

| Metric | Result |
|---|---|
| Total Tests | 17 |
| Passed | 17 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |
| Build Status | SUCCESS |
| Defect Resolution | Verified |

## 10. Business Impact

If this defect existed in a production banking system,
customers could be prevented from accessing their
entire available balance.

Potential consequences include customer dissatisfaction,
transaction interruptions, and increased support requests.

## 11. Lessons Learned

- Boundary value testing is important for identifying
  comparison and validation errors.
- Automated tests can detect unintended changes in
  application behavior.
- Small changes in comparison operators can have
  significant functional consequences.
- Regression testing helps verify that defect corrections
  do not negatively affect existing functionality.

## 12. Final Assessment

The intentionally introduced defect was successfully
detected through automated testing, analyzed, corrected,
and verified through subsequent regression testing.

This exercise demonstrates the defect management
lifecycle within an automated QA environment.

## 13. Related Documentation

- [Test Plan](TEST_PLAN.md)
- [Test Case Matrix](TEST_CASES.md)
- [Test Execution Report](TEST_RESULTS.md)