# Banking QA Automation — Test Cases

## Overview

This document outlines the automated test cases implemented
for the Java banking application using JUnit 5.

The test suite validates account initialization, deposits,
withdrawals, transaction accuracy, exception handling,
and boundary conditions.

## Test Case Matrix

All monetary values are represented in cents.
Unless otherwise specified, each test begins with an
account balance of 50,000 cents ($500).

| Test ID | Test Method | Test Type | Priority | Test Data / Action | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|---|
| TC-001 | openingBalance() | Positive | High | Initialize account with 50000 | Balance equals 50000 | As expected | PASS |
| TC-002 | validDeposit() | Positive | High | Deposit 20000 | Balance equals 70000 | As expected | PASS |
| TC-003 | validWithdrawal() | Positive | High | Withdraw 10000 | Balance equals 40000 | As expected | PASS |
| TC-004 | insufficientFunds() | Negative / Boundary | High | Withdraw 50001 | Exception thrown; balance remains 50000 | As expected | PASS |
| TC-005 | negativeDeposit() | Negative | High | Deposit -100 | Exception thrown; balance remains 50000 | As expected | PASS |
| TC-006 | negativeWithdrawal() | Negative | High | Withdraw -100 | Exception thrown; balance remains 50000 | As expected | PASS |
| TC-007 | zeroDeposit() | Boundary | Medium | Deposit 0 | Exception thrown; balance remains 50000 | As expected | PASS |
| TC-008 | zeroWithdrawal() | Boundary | Medium | Withdraw 0 | Exception thrown; balance remains 50000 | As expected | PASS |
| TC-009 | fullWithdrawal() | Boundary | High | Withdraw 50000 | Balance equals 0 | As expected | PASS |
| TC-010 | negativeOpeningBalance() | Negative | High | Initialize account with -1 | Exception thrown | As expected | PASS |
| TC-011 | multipleTransactions() | Functional | High | Deposit 20000, withdraw 10000, withdraw 5000 | Balance equals 55000 | As expected | PASS |
| TC-012 | zeroOpeningBalance() | Boundary | Medium | Initialize account with 0 | Balance equals 0 | As expected | PASS |
| TC-013 | depositOneCent() | Boundary | Medium | Deposit 1 | Balance equals 50001 | As expected | PASS |
| TC-014 | withdrawOneCent() | Boundary | Medium | Withdraw 1 | Balance equals 49999 | As expected | PASS |
| TC-015 | withdrawFromEmptyAccount() | Negative | High | Initialize with 0 and withdraw 100 | Exception thrown; balance remains 0 | As expected | PASS |
| TC-016 | depositAfterEmptyingAccount() | Functional | High | Withdraw 50000, then deposit 10000 | Balance equals 10000 | As expected | PASS |
| TC-017 | withdrawOneCentOverBalance() | Negative / Boundary | High | Withdraw 50001 | Exception thrown; balance remains 50000 | As expected | PASS |

## Test Design Techniques

### Positive Testing
Verifies that valid banking operations produce the
expected results.

### Negative Testing
Verifies that invalid transactions are rejected and
that account balances remain unchanged.

### Boundary Value Analysis
Tests values at or near operational limits, including
zero, one cent, the full account balance, and amounts
exceeding the available balance.

### Functional Testing
Validates banking operations across multiple
transaction sequences.

### Regression Testing
The complete automated test suite is executed after
code changes to identify unintended changes in behavior.

## Test Execution Summary

| Metric | Result |
|---|---|
| Execution Date | December 2, 2026 |
| Total Tests | 17 |
| Passed | 17 |
| Failed | 0 |
| Errors | 0 |
| Skipped | 0 |
| Pass Rate | 100% |
| Build Status | SUCCESS |

## Test Maintenance

TC-004 and TC-017 currently validate the same
insufficient-funds boundary condition. This represents
an opportunity to reduce redundant testing and introduce
an additional edge case in a future update.

## Automation Details

- Framework: JUnit 5
- Programming Language: Java 17
- Build Tool: Apache Maven
- Code Coverage: JaCoCo
- Continuous Integration: GitHub Actions
- Test File: src/test/java/banking/BankAccountTest.java

## Execution Command

Run the complete automated test suite using:

`mvn clean test`