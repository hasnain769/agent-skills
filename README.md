# Development Workforce

> A comprehensive collection of AI agent skills for end-to-end software development automation.

[![Skills](https://img.shields.io/badge/skills-17-blue.svg)]()
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Overview

Development Workforce is a curated set of specialized AI skills designed to work together as a cohesive development team. Each skill focuses on a specific aspect of the software development lifecycle, from requirements gathering to production monitoring.

## 🎯 Skills Catalog

### Planning & Design

| Skill | Description |
|-------|-------------|
| **requirement-engineer** | Conducts discovery sessions, resolves ambiguity, creates PRD/SPEC documents |
| **architecture-blueprinter** | Translates requirements into technical designs, selects tech stacks |
| **api-spec-designer** | Designs and validates API contracts (OpenAPI, GraphQL, gRPC) |
| **risk-architect** | Identifies security vulnerabilities, bottlenecks, and cost risks |

### Development

| Skill | Description |
|-------|-------------|
| **tdd-enforcer** | Implements Test-Driven Development loop (Red → Green → Refactor) |
| **clean-code-guardian** | Audits code for SOLID principles, DRYness, maintainability |
| **frontend-design** | Creates distinctive, production-grade UI with high design quality |
| **frontend-performance-expert** | Optimizes React/Next.js performance, Core Web Vitals |
| **backend-scale-specialist** | Database optimization, caching strategies, background jobs |
| **ui-ux-designer** | Enforces design systems, accessibility, responsive layouts |

### Quality & Security

| Skill | Description |
|-------|-------------|
| **security-auditor** | SAST, dependency auditing, secret scanning |
| **e2e-automation-master** | Browser-based E2E testing, visual regression |

### Operations & Maintenance

| Skill | Description |
|-------|-------------|
| **iac-provisioner** | Infrastructure as Code with Terraform/Pulumi |
| **observability-engineer** | OpenTelemetry instrumentation, logging, alerting |
| **root-cause-tracer** | Systematic RCA using 5-Whys methodology |
| **documentation-engineer** | API docs, READMEs, technical guides |
| **subagent-orchestrator** | Coordinates multi-agent parallel workflows |

## 📁 Structure

```
.agent/
└── skills/
    ├── requirement-engineer/
    │   ├── SKILL.md              # Main skill definition
    │   ├── templates/            # PRD, SPEC templates
    │   ├── references/           # Discovery questions
    │   └── scripts/              # Validation scripts
    ├── architecture-blueprinter/
    ├── api-spec-designer/
    └── ... (17 skills total)
```

Each skill follows a consistent structure:
- **SKILL.md** - Core instructions and trigger criteria
- **templates/** - Reusable document templates
- **references/** - Best practices and decision guides
- **scripts/** - Automation and validation tools

## 🚀 Quick Start

### Using with Claude/Antigravity

1. Clone this repository to your project
2. Skills are automatically detected and available
3. Trigger skills via keywords or explicit requests

### Trigger Examples

```
"I want to build a task management app"     → requirement-engineer
"Design the system architecture"            → architecture-blueprinter
"Create the API spec"                       → api-spec-designer
"Implement the user authentication"         → tdd-enforcer
"Review my code for quality"                → clean-code-guardian
"Document the API"                          → documentation-engineer
```

## 🔄 Workflow Integration

Skills are designed to work in sequence:

```
requirement-engineer → architecture-blueprinter → api-spec-designer
                              ↓
                        risk-architect
                              ↓
    ┌─────────────────────────┼─────────────────────────┐
    ↓                         ↓                         ↓
tdd-enforcer          frontend-design          backend-scale-specialist
    ↓                         ↓                         ↓
clean-code-guardian   frontend-performance     security-auditor
    ↓                         ↓                         ↓
    └─────────────────────────┼─────────────────────────┘
                              ↓
                     e2e-automation-master
                              ↓
                      iac-provisioner
                              ↓
                    observability-engineer
                              ↓
                    documentation-engineer
```

## 📝 Key Features

- **Consistent Frontmatter**: Each skill uses standardized YAML frontmatter
- **Clear Trigger Criteria**: Skills activate on specific keywords/contexts
- **Downstream Integration**: Skills reference and hand off to each other
- **Validation Scripts**: Python scripts for document/spec validation
- **Rich Templates**: Production-ready templates for common documents

## 🛠️ Included Tools

| Script | Skill | Purpose |
|--------|-------|---------|
| `validate_spec.py` | requirement-engineer | Validates PRD/SPEC completeness |
| `check_alignment.py` | architecture-blueprinter | Checks SPEC→ARCH mapping |
| `validate_oas.py` | api-spec-designer | OpenAPI spec validation |
| `cost_estimator.py` | risk-architect | Infrastructure cost projection |
| `secret_scanner.py` | security-auditor | Detects hardcoded secrets |
| `lint_wrapper.py` | clean-code-guardian | Multi-language linting |
| `doc_sync_checker.py` | documentation-engineer | Finds broken links/TODOs |

## 📄 License

MIT License - See [LICENSE](LICENSE) for details.

## 🤝 Contributing

Contributions welcome! Each skill follows the structure defined in the skill-creator guidelines.

---

**Built for AI-powered software development teams** 🚀
