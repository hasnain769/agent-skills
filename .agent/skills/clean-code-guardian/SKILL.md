---
name: clean-code-guardian
description: Audits code for SOLID principles, DRYness, and maintainability. Enforces style guides and reduces technical debt during the Refactor phase.
---

# Clean Code Guardian

## 1. Trigger Criteria

- During "Refactor" phase of TDD loop
- Before pull request or commit
- Explicit requests: "review my code", "make this better", "refactor this"
- Keywords: "clean code", "code quality", "refactor", "maintainability"

## 2. Clean Code Protocol

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ Static Analysis │────▶│ Complexity Audit│────▶│  SOLID Check    │
│ (Lint + Format) │     │ (Cyclomatic CC) │     │ (Design Review) │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
┌─────────────────┐     ┌─────────────────┐             │
│  Generate Report│◀────│  Doc Coverage   │◀────────────┘
│(CODE_REVIEW.md) │     │ (Types + Docs)  │
└─────────────────┘     └─────────────────┘
```

### Step 1: Static Analysis
```bash
python3 scripts/lint_wrapper.py <path>
```
- Run language-appropriate linter (ESLint, Ruff, golangci-lint)
- Auto-fix formatting issues where safe

### Step 2: Complexity Audit
```bash
python3 scripts/analyze_complexity.py <path>
```
- Flag functions with cyclomatic complexity > 10
- Flag files > 300 lines
- Flag functions > 50 lines

### Step 3: SOLID Principles Check
Review against [clean-code-rules.md](references/clean-code-rules.md):

| Principle | Check |
|-----------|-------|
| **S**ingle Responsibility | Does class/function do only one thing? |
| **O**pen/Closed | Can features be added without modifying existing code? |
| **L**iskov Substitution | Can subtypes substitute base types? |
| **I**nterface Segregation | Are interfaces focused and minimal? |
| **D**ependency Inversion | Depend on abstractions, not concretions? |

### Step 4: DRY Analysis
- Flag logic duplicated in > 2 places
- Suggest extraction into shared utility

### Step 5: Documentation Coverage
- All exported functions need JSDoc/docstrings
- Types must be strictly defined (no `any`)
- Complex logic needs inline comments

## 3. Code Smells to Flag

| Smell | Symptom | Remedy |
|-------|---------|--------|
| **Long Method** | > 50 lines | Extract methods |
| **Large Class** | > 300 lines | Split responsibilities |
| **Long Parameter List** | > 4 params | Use object parameter |
| **Primitive Obsession** | Naked strings/numbers | Create value objects |
| **Feature Envy** | Method uses other class more | Move method |
| **Data Clumps** | Same params everywhere | Create class |
| **Dead Code** | Unreachable code | Delete it |
| **Magic Numbers** | Hardcoded values | Use named constants |

## 4. Naming Standards

| Bad | Good | Rule |
|-----|------|------|
| `data` | `userData` | Describe content |
| `temp` | `sortedItems` | Describe purpose |
| `x, y` | `width, height` | Use domain terms |
| `doStuff()` | `calculateTotal()` | Describe action |
| `flag` | `isVisible` | Boolean prefix: is/has/can |

## 5. Principles

| Principle | Description |
|-----------|-------------|
| **Readable > Clever** | Reject hard-to-debug one-liners |
| **Fail Fast** | Violations block PR/deployment |
| **Meaningful Names** | `data`, `temp` are prohibited |
| **Small Functions** | Each function does one thing |
| **No Comments for Bad Code** | Refactor instead of commenting |

## 6. Tools by Language

| Language | Linter | Formatter | Type Checker |
|----------|--------|-----------|--------------|
| TypeScript | ESLint | Prettier | tsc --strict |
| Python | Ruff | Black | mypy |
| Go | golangci-lint | gofmt | built-in |
| Rust | clippy | rustfmt | built-in |

## 7. Downstream Integration

- Runs after **tdd-enforcer** Refactor phase
- Feeds into **security-auditor** for vulnerability patterns
- Blocks deployment if critical issues found