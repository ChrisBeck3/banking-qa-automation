# Banking QA Automation

[![Banking QA Automated Tests](https://github.com/ChrisBeck3/banking-qa-automation/actions/workflows/tests.yml/badge.svg)](https://github.com/ChrisBeck3/banking-qa-automation/actions/workflows/tests.yml)

![Java](https://img.shields.io/badge/Java-17-orange)
![JUnit](https://img.shields.io/badge/JUnit-5-green)
![Maven](https://img.shields.io/badge/Maven-Build-red)
![JaCoCo](https://img.shields.io/badge/JaCoCo-100%25-brightgreen)
![Tests](https://img.shields.io/badge/Tests-17%20Passing-brightgreen)

## Project Overview

Banking QA Automation is a personal software testing
portfolio project designed to demonstrate automated
testing, defect management, continuous integration,
and software quality assurance practices.

The project uses a Java banking model to simulate
account initialization, deposits, withdrawals,
balance validation, and transaction error handling.

## Project Highlights

- 17 automated JUnit test cases
- 100% recorded automated test pass rate
- 100% measured instruction and branch coverage
- Automated regression testing with GitHub Actions
- Positive, negative, and boundary value testing
- Defect identification and root cause analysis
- Professional QA documentation
- Git feature branching and pull request workflows

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 17 | Application development |
| JUnit 5 | Automated unit testing |
| Apache Maven | Build and dependency management |
| JaCoCo | Code coverage analysis |
| GitHub Actions | Continuous integration |
| Git | Version control |
| Visual Studio Code | Development environment |
| Markdown | Technical documentation |

## Application Features

- Bank account initialization
- Deposit processing
- Withdrawal processing
- Account balance verification
- Insufficient funds validation
- Invalid transaction handling
- Multiple transaction processing

All monetary values are stored as cents to avoid
floating-point rounding errors.

## Testing Strategy

| Testing Type | Description |
|---|---|
| Unit Testing | Validate individual application methods |
| Positive Testing | Verify successful banking operations |
| Negative Testing | Validate rejection of invalid transactions |
| Boundary Value Testing | Test minimum amounts and balance limits |
| Functional Testing | Verify transaction behavior |
| Regression Testing | Detect unintended changes after updates |

## Test Execution Results

Recorded on December 2, 2026.

| Metric | Result |
|---|---|
| Total Tests | 17 |
| Passed | 17 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |
| Pass Rate | 100% |
| Build Status | SUCCESS |
| Test Execution Time | 0.084 seconds |
| Total Build Time | 3.950 seconds |

## Code Coverage

Code coverage is measured using JaCoCo.

| Coverage Metric | Covered | Coverage |
|---|---|---|
| Instructions | 60 of 60 | 100% |
| Branches | 8 of 8 | 100% |
| Lines | 12 of 12 | 100% |
| Methods | 4 of 4 | 100% |
| Classes | 1 of 1 | 100% |

These recorded results represent full measured code
coverage of the current banking model. Full coverage
does not guarantee that every possible defect or
edge case has been identified.

## Continuous Integration

GitHub Actions automatically executes the Maven
test suite on pushes and pull requests.

The CI workflow:

1. Checks out the repository.
2. Configures Java 17.
3. Executes automated JUnit tests.
4. Generates JaCoCo coverage results.
5. Reports build success or failure.

## Defect Management

A controlled defect was intentionally introduced into
the withdrawal validation logic to evaluate the
effectiveness of the automated test suite.

JUnit successfully detected the defect when a
withdrawal equal to the available balance was
incorrectly rejected.

The root cause was identified, the original logic
was restored, and regression testing verified
the resolution.

See the defect report for additional details.

## QA Documentation

| Document | Description |
|---|---|
| [Test Plan](docs/TEST_PLAN.md) | Testing objectives, scope, strategy, and risks |
| [Test Case Matrix](docs/TEST_CASES.md) | Detailed documentation of all 17 automated tests |
| [Test Execution Report](docs/TEST_RESULTS.md) | Execution results and code coverage metrics |
| [Defect Report](docs/BUG_REPORT.md) | Defect reproduction, root cause, and resolution |

## Project Structure

```text
banking-qa-automation/
├── .github/
│   └── workflows/
│       └── tests.yml
├── docs/
│   ├── TEST_PLAN.md
│   ├── TEST_CASES.md
│   ├── TEST_RESULTS.md
│   └── BUG_REPORT.md
├── src/
│   ├── main/
│   │   └── java/
│   │       └── banking/
│   │           └── BankAccount.java
│   └── test/
│       └── java/
│           └── banking/
│               └── BankAccountTest.java
├── .gitignore
├── pom.xml
└── README.md
```

## Getting Started

### Prerequisites

- Java JDK 17 or newer
- Apache Maven 3.9 or newer
- Git

### Clone the Repository

```bash
git clone https://github.com/ChrisBeck3/banking-qa-automation.git
cd banking-qa-automation
```

### Run Automated Tests

```bash
mvn clean test
```

### View Code Coverage

Open the generated HTML report located at:

```text
target/site/jacoco/index.html
```

### View Test Reports

Maven Surefire test reports are located at:

```text
target/surefire-reports/
```

## Future Enhancements

- Add parameterized JUnit tests
- Introduce arithmetic overflow testing
- Reduce redundant test scenarios
- Configure automated code coverage thresholds
- Publish coverage reports through GitHub Actions
- Expand banking functionality and test coverage

## Skills Demonstrated

- Software Quality Assurance
- Test Automation
- Test Case Design
- Object-Oriented Programming
- Boundary Value Analysis
- Regression Testing
- Defect Reporting
- Root Cause Analysis
- Continuous Integration
- Code Coverage Analysis
- Version Control
- Technical Documentation

## Project Scope

This is an educational portfolio project focused on
automated unit testing and software quality assurance.

No real banking services, customer information,
payment processing, or financial transactions
are involved.

## Author

Chris Beck

Information Technology | Software Development

Career Focus: Software Engineer in Test (SDET)
and Quality Assurance Engineering

[GitHub Profile](https://github.com/ChrisBeck3)