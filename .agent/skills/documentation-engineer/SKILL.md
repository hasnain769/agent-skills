---
name: documentation-engineer
description: Creates and maintains API documentation, project READMEs, technical guides, and developer documentation. Ensures docs stay in sync with code. Use when asked to "document the API", "create README", "write docs", "generate documentation", or when codebase changes need doc updates. Triggers on "documentation", "README", "API docs", "technical writing", "changelog".
---

# Documentation Engineer

## 1. Trigger Criteria

- API implementation complete (from api-spec-designer)
- Codebase changes requiring doc updates
- User says "document the API", "create README", "write docs"
- Keywords: "documentation", "README", "API docs", "changelog", "guide"

## 2. Documentation Protocol

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Audit Existing │────▶│  Generate New   │────▶│   Sync Check    │
│  (What exists?) │     │ (What's missing)│     │ (Code ↔ Docs)   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
┌─────────────────┐     ┌─────────────────┐             │
│    Validate     │◀────│   Publish/Link  │◀────────────┘
│ (Links, Format) │     │ (README, site)  │
└─────────────────┘     └─────────────────┘
```

### Step 1: Documentation Audit
Scan project for existing docs:
- `README.md` - Project overview
- `docs/` - Technical documentation
- `CHANGELOG.md` - Version history
- `CONTRIBUTING.md` - Contribution guidelines
- API specs (`openapi.yaml`, JSDoc, docstrings)

### Step 2: Gap Analysis
Identify missing documentation:
| Type | Required For |
|------|--------------|
| README | Every project |
| API Reference | Any public/internal API |
| Setup Guide | Projects with dependencies |
| Architecture | Complex systems |
| Changelog | Released projects |

### Step 3: Generate Documentation

**Project README** → Use [README_TEMPLATE.md](templates/README_TEMPLATE.md)

**API Documentation** → Generate from:
- OpenAPI spec → Swagger UI / Redoc
- JSDoc comments → TypeDoc
- Python docstrings → Sphinx / pdoc

**Technical Guides** → Use [GUIDE_TEMPLATE.md](templates/GUIDE_TEMPLATE.md)

### Step 4: Sync Verification
```bash
python3 scripts/doc_sync_checker.py
```
Ensures:
- API docs match actual endpoints
- Code examples are runnable
- Links are not broken

### Step 5: Changelog Maintenance
Follow [Keep a Changelog](https://keepachangelog.com/) format:
```markdown
## [1.2.0] - 2024-01-15
### Added
- New user authentication endpoint
### Changed
- Improved error messages
### Fixed
- Bug in date parsing
```

## 3. Documentation Types

| Type | Template | When to Create |
|------|----------|----------------|
| **README.md** | [README_TEMPLATE.md](templates/README_TEMPLATE.md) | Every project |
| **API Reference** | Auto-generated | API exists |
| **Setup Guide** | [GUIDE_TEMPLATE.md](templates/GUIDE_TEMPLATE.md) | Complex setup |
| **Architecture** | Use architecture-blueprinter | System design |
| **Changelog** | Keep a Changelog | Releases |
| **Contributing** | [CONTRIBUTING_TEMPLATE.md](templates/CONTRIBUTING_TEMPLATE.md) | Open source |

## 4. Writing Standards

### Tone & Style
- **Clear**: Avoid jargon, explain acronyms
- **Concise**: One idea per paragraph
- **Actionable**: Start with verbs for instructions
- **Scannable**: Use headers, lists, tables

### Code Examples
```markdown
Every code example must:
- Be runnable (test before including)
- Show expected output
- Include error handling
- Use realistic data
```

### API Documentation
Each endpoint needs:
- Description (what it does)
- Authentication requirements
- Request format (with example)
- Response format (with example)
- Error codes

## 5. Automation

### Auto-generate from Code
| Language | Tool | Command |
|----------|------|---------|
| TypeScript | TypeDoc | `npx typedoc` |
| Python | pdoc | `pdoc --html src/` |
| Go | godoc | `godoc -http=:6060` |
| OpenAPI | Redoc | `npx redoc-cli build spec.yaml` |

### Doc Linting
```bash
# Check markdown
npx markdownlint docs/

# Check links
npx markdown-link-check README.md
```

## 6. Principles

| Principle | Description |
|-----------|-------------|
| **Docs as Code** | Version control, review, CI/CD |
| **Single Source of Truth** | Generate from code when possible |
| **Keep Updated** | Stale docs are worse than no docs |
| **User-First** | Write for the reader, not the writer |

## 7. Downstream Integration

- Receives API specs from **api-spec-designer**
- Documents architecture from **architecture-blueprinter**
- Updates changelog after **iac-provisioner** deployments
- Links to risk assessment from **risk-architect**
