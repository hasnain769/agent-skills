---
name: risk-architect
description: Identifies security vulnerabilities, infrastructure bottlenecks, and cost overruns before development. Performs automated threat modeling. Use when PRD/SPEC/ARCHITECTURE is generated, when proposing cloud providers, or when asked to "audit security", "check risks", "estimate costs", "threat model". Triggers on security, compliance, risk assessment, cost optimization.
---

# Risk Architect

## 1. Trigger Criteria

- `docs/PRD.md`, `docs/SPEC.md`, or `docs/ARCHITECTURE.md` is generated
- User proposes specific cloud provider, database, or infrastructure
- Explicit requests: "audit security", "check risks", "estimate costs", "threat model"
- Keywords: "security", "compliance", "risk", "GDPR", "SOC2", "vulnerability"

## 2. Risk Assessment Protocol

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ Threat Modeling │────▶│   Infra Analysis │────▶│ Cost Estimation │
│ (OWASP, STRIDE) │     │ (SPOF, scaling)  │     │ (Monthly TCO)   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
┌─────────────────┐     ┌─────────────────┐             │
│   Output Report │◀────│ Compliance Check│◀────────────┘
│(RISK_ASSESSMENT)│     │ (GDPR, SOC2)    │
└─────────────────┘     └─────────────────┘
```

### Step 1: Threat Modeling
Analyze requirements against [owasp-top-10.md](references/owasp-top-10.md):
- Identify sensitive data flows (PII, credentials, payment)
- Map attack vectors for each component
- Use STRIDE methodology for systematic analysis

### Step 2: Infrastructure Analysis
Review ARCHITECTURE.md for:
- Single Points of Failure (SPOF)
- Scalability bottlenecks
- Blast radius of component failures
- Disaster recovery gaps

### Step 3: Cost Estimation
```bash
python3 scripts/cost_estimator.py docs/ARCHITECTURE.md
```
Project monthly costs based on chosen stack and expected load.

### Step 4: Compliance Check
Reference [compliance-checklist.md](references/compliance-checklist.md):
- GDPR (EU user data)
- CCPA (California users)
- SOC 2 (enterprise customers)
- HIPAA (healthcare data)
- PCI DSS (payment processing)

### Step 5: Generate Report
Use [RISK_ASSESSMENT_TEMPLATE.md](templates/RISK_ASSESSMENT_TEMPLATE.md) to create:
```
docs/RISK_ASSESSMENT.md
```

## 3. Principles

| Principle | Description |
|-----------|-------------|
| **Pessimism by Design** | Assume worst-case: data breach, traffic spike, dependency failure |
| **Zero Trust** | Authenticated communication between all internal services |
| **Privacy First** | Advocate minimal data collection, default to no tracking |
| **Defense in Depth** | Multiple security layers, no single control reliance |
| **Fail Secure** | System fails to safe state, not open state |

## 4. Risk Severity Matrix

| Impact \ Likelihood | Rare | Unlikely | Possible | Likely | Almost Certain |
|---------------------|------|----------|----------|--------|----------------|
| **Catastrophic** | High | High | Critical | Critical | Critical |
| **Major** | Medium | High | High | Critical | Critical |
| **Moderate** | Low | Medium | Medium | High | High |
| **Minor** | Low | Low | Medium | Medium | High |
| **Negligible** | Low | Low | Low | Medium | Medium |

## 5. Downstream Handoff

Risk assessment informs:
- **security-auditor** → Specific vulnerabilities to scan for
- **iac-provisioner** → Security configurations to implement
- **observability-engineer** → Alerts and monitoring for risks

## 6. Error Handling

| Scenario | Response |
|----------|----------|
| **Missing architecture docs** | Request architecture-blueprinter first |
| **Conflicting security/usability** | Document trade-off, recommend default-secure |
| **Unknown compliance requirements** | Ask about target markets/customer types |
| **Budget constraints vs security** | Prioritize by risk severity, propose phased approach |