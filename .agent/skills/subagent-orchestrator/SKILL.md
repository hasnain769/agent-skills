---
name: subagent-orchestrator
description: Manages multi-agent workflows. Splits complex project specs into parallel tasks and coordinates sub-agents to execute them.
---

# Subagent Orchestrator

## 1. Trigger Criteria

- `ARCHITECTURE.md` defines multiple distinct modules
- User asks to "speed up development", "work in parallel"
- Keywords: "parallel", "multi-agent", "delegate", "split work"

## 2. Orchestration Protocol

```
┌─────────────────────────────────────────────────────────┐
│                    ORCHESTRATOR                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │ Worker A │  │ Worker B │  │ Worker C │              │
│  │(Frontend)│  │(Backend) │  │  (QA)    │              │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘              │
│       │             │             │                     │
│       └─────────────┼─────────────┘                     │
│                     ▼                                   │
│              ┌──────────┐                               │
│              │  Merge   │                               │
│              └──────────┘                               │
└─────────────────────────────────────────────────────────┘
```

### Step 1: Task Decomposition
From ARCHITECTURE.md, identify independent work streams:
```
Module A: Auth Service (Backend worker)
Module B: User Dashboard (Frontend worker)
Module C: API Tests (QA worker)
```

### Step 2: Role Assignment

| Role | Focus | Skills Used |
|------|-------|-------------|
| Frontend Worker | UI components | frontend-design, ui-ux-designer |
| Backend Worker | API, database | backend-scale-specialist, api-spec-designer |
| QA Worker | Testing | tdd-enforcer, e2e-automation-master |

### Step 3: Context Isolation
Each worker receives ONLY:
- Relevant files for their module
- Interface contracts (API specs)
- Shared types/schemas

**Never share entire codebase** → Prevents context bloat

### Step 4: Synchronization
```
1. Workers complete tasks independently
2. Orchestrator collects outputs
3. Merge code (resolve conflicts)
4. Run integration tests (tdd-enforcer)
5. Validate combined result
```

## 3. Coordination Patterns

### API Contract First
```yaml
# Define interface before parallel work
POST /api/users
  Request: { email, name }
  Response: { id, email, name }
```

### Event-Driven Integration
```
Module A publishes: UserCreated
Module B subscribes: UserCreated → Send welcome email
```

## 4. Principles

| Principle | Description |
|-----------|-------------|
| **Independence** | Never assign same file to two workers |
| **Verification** | Run tdd-enforcer on merged code |
| **Clear Contracts** | Define interfaces before parallel work |
| **Minimal Context** | Each worker gets only what they need |

## 5. Downstream Integration

- Spawns workers using all other skills
- Coordinates **tdd-enforcer** for integration tests
- Reports to user via delegation log