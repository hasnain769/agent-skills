---
name: architecture-blueprinter
description: Translates functional requirements into technical system designs, chooses tech stacks, and creates architectural diagrams. Use when a user provides SPEC.md/PRD.md, asks to "design the system", "choose a stack", "plan the database", or during transition from requirements to implementation. Triggers on "architecture", "system design", "tech stack", "infrastructure", "ERD", "data model".
---

# Architecture Blueprinter

## 1. Trigger Criteria

- User provides a `docs/SPEC.md` or `docs/PRD.md` (output from requirement-engineer)
- Explicit requests: "design the system", "choose a stack", "plan the database"
- Transition from requirements gathering to implementation phase
- Keywords: "architecture", "system design", "infrastructure", "ERD", "scalability"

## 2. Execution Workflow

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Input Analysis │────▶│ Stack Selection │────▶│    Drafting     │
│  (Read SPEC.md) │     │ (Decision Matrix)│     │ (ARCHITECTURE.md)│
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
┌─────────────────┐     ┌─────────────────┐             │
│    Validation   │◀────│  Data Modeling  │◀────────────┘
│ (check_alignment)│     │  (ERD, Schemas) │
└─────────────────┘     └─────────────────┘
```

### Step 1: Input Analysis
Read `docs/SPEC.md` from requirement-engineer. Extract:
- Functional requirements → Components needed
- Non-functional requirements → Infrastructure constraints
- Tech stack preferences → Decision matrix inputs

### Step 2: Stack Selection
Consult [decision-matrices.md](references/decision-matrices.md) for:
- Database type (SQL vs NoSQL vs Graph)
- API style (REST vs GraphQL vs gRPC)
- Hosting strategy (Serverless vs Containers vs VMs)
- Frontend framework (if applicable)

Reference [stack-standards.json](references/stack-standards.json) for approved technologies.

### Step 3: Drafting
Generate `docs/ARCHITECTURE.md` using [ARCHITECTURE_TEMPLATE.md](templates/ARCHITECTURE_TEMPLATE.md):
- System overview diagram (Mermaid)
- Component breakdown with responsibilities
- Data flow and integration points
- Infrastructure schema

### Step 4: Data Modeling
- Define primary entities and relationships (ERD)
- Document data flow between components
- Identify storage patterns (caching, queues, events)

### Step 5: Validation
```bash
python3 scripts/check_alignment.py docs/SPEC.md docs/ARCHITECTURE.md
```
Ensures every SPEC requirement maps to an architectural component.

## 3. Core Principles

| Principle | Description |
|-----------|-------------|
| **Separation of Concerns** | Decoupled frontend/backend unless monolith requested |
| **Security by Design** | Every blueprint includes Auth/AuthZ strategy |
| **Scalability First** | Design for 10x current projected load |
| **Cost-Awareness** | Prefer serverless/managed for MVPs |
| **Diagram-Driven** | All decisions visualized in Mermaid |

## 4. Output Definition

The final `docs/ARCHITECTURE.md` must contain:
- High-Level System Diagram (Mermaid)
- Component Breakdown with responsibilities
- Data Model / ERD
- Infrastructure Schema
- API Design Pattern decision
- Security Architecture

## 5. Downstream Handoff

After validation, architecture is ready for:
- **api-spec-designer** → Designs API contracts based on component interfaces
- **risk-architect** → Analyzes infrastructure for vulnerabilities
- **iac-provisioner** → Provisions infrastructure from schema

## 6. Error Handling

| Scenario | Response |
|----------|----------|
| **Conflicting NFRs** | "High Performance" + "Low-cost Hosting" → Flag trade-off, request priority |
| **Unsupported Stack** | User requests legacy tech → Warn but proceed if instructed |
| **Missing SPEC sections** | Cannot determine requirements → Request SPEC completion first |
| **Scale uncertainty** | Unknown load → Document assumptions, propose monitoring strategy |