# Banking QA Automation — Test Plan

## 1. Project Overview

The Banking QA Automation project is a Java-based banking model that simulates basic account operations. Automated testing is used to validate application functionality, transaction accuracy, and error handling.

## 2. Testing Objectives

- Verify that banking transactions are processed correctly.
- Validate account balances after deposits and withdrawals.
- Ensure invalid transactions are rejected.
- Verify that rejected transactions do not modify account balances.
- Identify software defects through automated testing.
- Prevent regressions through continuous integration.
- Measure application code coverage.

## 3. Testing Scope

### In Scope

- Account initialization
- Deposits
- Withdrawals
- Balance verification
- Insufficient funds validation
- Invalid transaction amounts
- Boundary value testing
- Exception handling
- Multiple transaction sequences

### Out of Scope

- User interface testing
- Database testing
- API integration testing
- Authentication and authorization
- Real banking transactions
- Performance and load testing

## 4. Testing Strategy

| Testing Type | Description |
|---|---|
| Unit Testing | Validate individual application methods. |
| Functional Testing | Verify expected banking operations. |
| Positive Testing | Confirm valid transactions are processed correctly. |
| Negative Testing | Verify invalid transactions are rejected. |
| Boundary Value Testing | Test minimum amounts and account balance limits. |
| Regression Testing | Rerun existing tests after application changes. |

## 5. Testing Environment

| Component | Technology |
|---|---|
| Operating System | Windows |
| Programming Language | Java 17 |
| Testing Framework | JUnit 5 |
| Build Tool | Apache Maven |
| Code Coverage | JaCoCo |
| Version Control | Git |
| Repository Hosting | GitHub |
| Continuous Integration | GitHub Actions |
| Development Environment | Visual Studio Code |

## 6. Entry Criteria

- Application source code is available.
- Java and Maven are configured.
- Automated test cases are implemented.
- Required project dependencies are installed.

## 7. Exit Criteria

- All automated tests pass.
- No unresolved critical defects remain.
- GitHub Actions workflow completes successfully.
- Code coverage report is generated.
- Test execution results are documented.

## 8. Defect Management

Defects are documented using GitHub Issues. Bug reports include reproduction steps, expected results, actual results, severity, root cause, and resolution details.

Regression testing is performed after defect resolution to verify that existing functionality remains unaffected.

## 9. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Incorrect transaction calculations | Automated balance assertions |
| Invalid transactions being accepted | Negative and boundary value testing |
| Regression defects | Automated CI test execution |
| Insufficient test coverage | JaCoCo coverage analysis |
| Unstable code changes | Feature branches and pull requests |

## 10. Test Deliverables

- Automated JUnit test suite
- Test plan
- Test case documentation
- Test execution report
- Defect report
- JaCoCo code coverage report
- GitHub Actions workflow results