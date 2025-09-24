# CodeCrucible

> **Where Clarity contracts are forged and refined through rigorous testing**

CodeCrucible is a comprehensive smart contract testing framework designed specifically for the Stacks ecosystem and Clarity programming language. It provides developers with powerful tools to create, execute, and analyze tests for their smart contracts, ensuring code quality and reliability before deployment.

##  Features

- **Comprehensive Test Suites**: Create and organize test cases with detailed descriptions and metadata
- **Assertion Framework**: Built-in assertion types for thorough contract validation
- **Code Coverage Analytics**: Track function and line coverage across your contracts
- **Gas Usage Monitoring**: Monitor and optimize gas consumption for each test case
- **Execution Time Tracking**: Performance profiling for your smart contract functions
- **On-Chain Test Registry**: All test results are stored immutably on the Stacks blockchain
- **Clarinet Integration**: Seamless integration with Clarinet development environment

## Architecture

CodeCrucible consists of several key components:

- **Test Suites**: Logical groupings of related test cases
- **Test Cases**: Individual tests with expected vs actual result validation
- **Assertions**: Granular validations within test cases
- **Coverage Metrics**: Code coverage tracking and reporting
- **Execution Analytics**: Performance and gas usage monitoring

## Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) >= 1.0.0
- [Stacks CLI](https://docs.stacks.co/docs/stacks-cli) >= 6.0.0
- Node.js >= 16.0.0

##  Installation

1. Clone the repository:
```bash
git clone https://github.com/ogechi91/CodeCrucible.git
cd codecrucible
```

2. Initialize Clarinet project:
```bash
clarinet new codecrucible-project
cd codecrucible-project
```

3. Add CodeCrucible contract to your project:
```bash
cp ../contracts/codecrucible.clar contracts/
```

4. Update `Clarinet.toml`:
```toml
[contracts.codecrucible]
path = "contracts/codecrucible.clar"
```

##  Quick Start

### 1. Create a Test Suite

```clarity
;; Create a new test suite for your contract
(contract-call? .codecrucible create-test-suite 
  "Token Contract Tests" 
  "Comprehensive tests for SIP-10 token implementation")
```

### 2. Add Test Cases

```clarity
;; Add a test case to verify token transfer functionality
(contract-call? .codecrucible add-test-case 
  u1                           ;; suite-id
  "Transfer Success"           ;; test name
  "Should transfer tokens between accounts" ;; description
  "function-call"              ;; test type
  "ok(true)")                  ;; expected result
```

### 3. Execute Tests

```clarity
;; Execute the test and record results
(contract-call? .codecrucible execute-test 
  u1                           ;; suite-id
  u1                           ;; test-id
  "ok(true)"                   ;; actual result
  u150                         ;; execution time (microseconds)
  u5000)                       ;; gas used
```

### 4. Add Assertions

```clarity
;; Add detailed assertions for granular testing
(contract-call? .codecrucible add-assertion
  u1                           ;; suite-id
  u1                           ;; test-id
  "equals"                     ;; assertion type
  "1000"                       ;; expected value
  "1000"                       ;; actual value
  "Balance should be 1000 tokens")  ;; assertion message
```

##  Usage Examples

```

### Monitoring Code Coverage

```clarity
;; Update coverage metrics for your contract
(contract-call? .codecrucible update-coverage
  "my-token-contract"          ;; contract name
  u10                          ;; total functions
  u8                           ;; tested functions
  u250                         ;; total lines
  u200)                        ;; covered lines
```

##  Analytics & Reporting

### View Test Results

```clarity
;; Get test suite information
(contract-call? .codecrucible get-test-suite u1)

;; Get specific test case results
(contract-call? .codecrucible get-test-case u1 u1)

;; Calculate success rate
(contract-call? .codecrucible get-suite-success-rate u1)
```

### Coverage Analysis

```clarity
;; Get coverage metrics
(contract-call? .codecrucible get-coverage "my-token-contract")
```

##  API Reference

### Public Functions

#### `create-test-suite`
Creates a new test suite for organizing related tests.
- **Parameters**: `name`, `description`
- **Returns**: `suite-id`

#### `add-test-case`
Adds a test case to an existing test suite.
- **Parameters**: `suite-id`, `name`, `description`, `test-type`, `expected-result`
- **Returns**: `test-id`

#### `execute-test`
Executes a test and records the results.
- **Parameters**: `suite-id`, `test-id`, `actual-result`, `execution-time`, `gas-used`
- **Returns**: `passed` (boolean)

#### `add-assertion`
Adds a detailed assertion to a test case.
- **Parameters**: `suite-id`, `test-id`, `assertion-type`, `expected`, `actual`, `message`
- **Returns**: `assertion-id`

#### `update-coverage`
Updates code coverage metrics for a contract.
- **Parameters**: `contract-name`, `total-functions`, `tested-functions`, `total-lines`, `covered-lines`
- **Returns**: `coverage-percentage`

### Read-Only Functions

#### `get-test-suite`
Retrieves test suite information.

#### `get-test-case`
Retrieves test case details.

#### `get-assertion`
Retrieves assertion information.

#### `get-coverage`
Retrieves coverage metrics.

#### `get-suite-success-rate`
Calculates success rate for a test suite.