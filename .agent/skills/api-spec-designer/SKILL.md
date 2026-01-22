---
name: api-spec-designer
description: Designs and validates API contracts (OpenAPI, GraphQL, gRPC). Ensures the "Source of Truth" for service communication. Use when ARCHITECTURE.md is finalized, when defining endpoints, or when asked to "design the API", "create swagger doc", "define endpoints", "create API contract". Triggers on "API spec", "OpenAPI", "endpoints", "REST API", "GraphQL schema".
---

# API Spec Designer

## 1. Trigger Criteria

- `docs/ARCHITECTURE.md` is finalized (output from architecture-blueprinter)
- Explicit requests: "design the API", "create swagger doc", "define endpoints"
- Sub-agents need interface contracts for service communication
- Keywords: "API spec", "OpenAPI", "endpoints", "REST", "GraphQL", "gRPC"

## 2. Execution Workflow

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ Resource Mapping│────▶│ Schema Definition│────▶│ Spec Generation │
│ (from SPEC.md)  │     │ (Request/Response)│     │ (OpenAPI/GraphQL)│
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
┌─────────────────┐     ┌─────────────────┐             │
│   Validation    │◀────│ Mock Generation │◀────────────┘
│ (validate_oas.py)│     │ (Example responses)│
└─────────────────┘     └─────────────────┘
```

### Step 1: Resource Mapping
From `docs/SPEC.md` and `docs/ARCHITECTURE.md`, identify:
- Resources (entities that need CRUD operations)
- Actions (non-CRUD operations)
- Relationships (nested resources)

### Step 2: Schema Definition
For each endpoint, define:
- HTTP method and path
- Request body/query params
- Response shape for each status code
- Authentication requirements

Consult [api-naming-conventions.md](references/api-naming-conventions.md) for standards.

### Step 3: Spec Generation
Choose format based on API style from ARCHITECTURE.md:

| API Style | Output | Template |
|-----------|--------|----------|
| REST | `docs/api-spec.yaml` (OpenAPI 3.1) | [openapi-template.yaml](templates/openapi-template.yaml) |
| GraphQL | `docs/schema.graphql` | [graphql-template.graphql](templates/graphql-template.graphql) |
| gRPC | `docs/*.proto` | [proto-template.proto](templates/proto-template.proto) |

### Step 4: Mock Generation
For every endpoint, provide example responses:
```yaml
responses:
  200:
    content:
      application/json:
        example:
          id: "uuid-here"
          name: "Example Name"
```

### Step 5: Validation
```bash
python3 scripts/validate_oas.py docs/api-spec.yaml
```

## 3. Principles

| Principle | Description |
|-----------|-------------|
| **Contract as Law** | Implementation must not deviate from spec |
| **Versioning** | All APIs versioned (`/api/v1/`) |
| **Idempotency** | Design PUT/DELETE for retry safety |
| **Consistency** | Same patterns across all endpoints |
| **Documentation** | Every endpoint has description + examples |

## 4. Naming Standards

**Quick Reference** (see [api-naming-conventions.md](references/api-naming-conventions.md) for full guide):

| Pattern | Correct | Incorrect |
|---------|---------|-----------|
| Resource paths | `/users`, `/orders` | `/getUsers`, `/user` |
| Nested resources | `/users/{id}/orders` | `/getUserOrders` |
| Actions | `POST /orders/{id}/cancel` | `POST /cancelOrder` |
| Query params | `?status=active&limit=10` | `?getActive=true` |

## 5. Downstream Handoff

API spec enables:
- **Frontend developers** → Type generation, mock server
- **Backend developers** → Contract to implement
- **tdd-enforcer** → API contract tests
- **e2e-automation-master** → Integration test scenarios

## 6. Error Handling

| Scenario | Response |
|----------|----------|
| **Ambiguous resource** | Clarify entity relationships with user |
| **Conflicting endpoints** | Propose consolidated design |
| **Missing ARCHITECTURE** | Request architecture-blueprinter first |
| **Complex nested resources** | Consider GraphQL recommendation |