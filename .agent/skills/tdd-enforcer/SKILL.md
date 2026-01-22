---
name: tdd-enforcer
description: Implements the Test-Driven Development (TDD) loop. Prevents writing implementation code before tests are defined and failing. Use when starting new feature implementation, fixing bugs, or adding business logic. Triggers on "implement feature", "fix bug", "add logic", "write tests first", "TDD".
---

# TDD Enforcer

## 1. Trigger Criteria

- Starting any new feature implementation
- `docs/ARCHITECTURE.md` or `docs/API_SPEC.yaml` is finalized  
- Bug is reported (create reproduction test first)
- Keywords: "implement", "fix bug", "add feature", "write tests", "TDD"

## 2. The TDD Protocol

> **CRITICAL**: This protocol MUST be followed in order. Skipping steps is a violation.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  🔴 RED     │────▶│  🟢 GREEN   │────▶│  🔷 REFACTOR│
│ Write Test  │     │ Make Pass   │     │ Clean Up    │
│ (Must Fail) │     │ (Minimal)   │     │ (Keep Pass) │
└─────────────┘     └─────────────┘     └─────────────┘
       ▲                                       │
       └───────────────────────────────────────┘
                    (Repeat)
```

### Phase 🔴 RED: Write Failing Test

1. Create test file in appropriate directory:
   - TypeScript: `__tests__/` or `*.test.ts`
   - Python: `tests/` or `test_*.py`
   - Go: `*_test.go` alongside source

2. Write test based on requirements from `docs/SPEC.md`

3. Run tests:
   ```bash
   python3 scripts/suite_orchestrator.py
   ```

4. **Success Criteria**: Test MUST FAIL ❌

### Phase 🟢 GREEN: Minimal Implementation

1. Write the *minimal* code to make the test pass
2. No extra features, no optimization
3. Run tests again

4. **Success Criteria**: Test MUST PASS ✅

### Phase 🔷 REFACTOR: Clean Up

1. Improve code quality (naming, duplication, structure)
2. Do NOT change external behavior
3. Run full test suite

4. **Success Criteria**: All tests still pass ✅

## 3. Framework Selection

Consult [test-frameworks.json](references/test-frameworks.json):

| Language | Framework | Command | Template |
|----------|-----------|---------|----------|
| TypeScript/JS | Vitest | `npm run test` | [vitest.test.ts](templates/vitest.test.ts) |
| Python | Pytest | `pytest` | [pytest_test.py](templates/pytest_test.py) |
| Go | go test | `go test ./...` | [go_test.go](templates/go_test.go) |
| React Components | Vitest + Testing Library | `npm run test` | See templates |

## 4. Test Types

| Type | Purpose | Speed | When to Use |
|------|---------|-------|-------------|
| **Unit** | Single function/class | <100ms | Default for TDD |
| **Integration** | Multiple components | <1s | After units pass |
| **E2E** | Full user flow | Slow | Use e2e-automation-master |
| **Contract** | API compatibility | Fast | API changes |

## 5. Principles

| Principle | Description |
|-----------|-------------|
| **Isolation** | Tests don't depend on external APIs (use mocks) |
| **One Assertion** | Each test tests one specific behavior |
| **Speed** | Unit tests < 100ms, mark slow tests as integration |
| **Coverage** | No production code without corresponding test |
| **Readability** | Tests serve as documentation |

## 6. Test Naming Convention

```
describe('FeatureName', () => {
  it('should [expected behavior] when [condition]', () => {
    // Arrange → Act → Assert
  });
});
```

**Python:**
```python
def test_feature_should_behavior_when_condition():
    # Arrange → Act → Assert
```

## 7. Mocking Guidelines

Reference [mocking-patterns.md](references/mocking-patterns.md):

- Mock external APIs (HTTP, database, file system)
- Don't mock what you own (your own modules)
- Prefer dependency injection for testability
- Use factories for test data

## 8. Downstream Integration

- **clean-code-guardian** → Validates refactored code quality
- **e2e-automation-master** → Handles browser/E2E tests
- **security-auditor** → Scans test code for leaked secrets

## 9. Error Handling

| Scenario | Response |
|----------|----------|
| **Test passes immediately** | ⚠️ Test may be wrong - verify it's testing the right thing |
| **Can't make test pass** | Break into smaller tests, check requirements |
| **Flaky tests** | Isolate external dependencies, add retries for integration |
| **Slow test suite** | Parallelize, categorize by type, run unit tests first |