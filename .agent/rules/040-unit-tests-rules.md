---
trigger: model_decision
description: Apply this rule to all changes. No modification is allowed without sufficient automated test coverage validating business rules and production safety.
---

# Unit Test Rule – Production Confidence Gate

## PURPOSE
Ensure confidence before deployment by validating business rules, edge cases, and UI-relevant outcomes.

---

## TESTING REQUIREMENTS
- xUnit is mandatory.
- Tests must exist per Slice.
- Tests must validate:
  - Happy path
  - Edge cases
  - Failure scenarios

---

## BANKING RULE COVERAGE
Tests must explicitly cover:
- Idempotency (no double charge)
- Insufficient funds
- Rollback on failure
- Invalid input scenarios

---

## UI-ORIENTED ASSERTIONS
Tests should validate:
- Clear error messages
- Deterministic error codes
- Explicit success / failure states

UI must not guess behavior.

---

## BLOCKING CONDITIONS
Reject the change if:
- Tests are missing or insufficient
- Branch coverage decreases on critical logic
- `dotnet test` fails
- Behavior is unverified

No tests → no production.
