---
name: observability-engineer
description: Instruments applications with OpenTelemetry. Sets up structured logging, distributed tracing, and symptom-based alerting.
---

# Observability Engineer

## 1. Trigger Criteria

- During deployment phase
- User says "add monitoring", "set up alerts", "instrument API"
- `risk-architect` identifies high availability requirement
- Keywords: "observability", "logging", "tracing", "metrics", "OpenTelemetry"

## 2. Instrumentation Protocol

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ Auto-Instrument │────▶│ Structured Logs │────▶│  Tracing Setup  │
│ (OTel SDK)      │     │ (JSON format)   │     │ (Spans, Context)│
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
┌─────────────────┐     ┌─────────────────┐             │
│   Dashboards    │◀────│    Alerting     │◀────────────┘
│ (Grafana)       │     │ (SLO-based)     │
└─────────────────┘     └─────────────────┘
```

### Step 1: Auto-Instrumentation
Install OTel SDK for runtime:

| Runtime | Package |
|---------|---------|
| Node.js | `@opentelemetry/auto-instrumentations-node` |
| Python | `opentelemetry-instrumentation` |
| Go | `go.opentelemetry.io/contrib/instrumentation` |

### Step 2: Structured Logging
**Mandatory log fields:**
```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "level": "info",
  "message": "User logged in",
  "trace_id": "abc123",
  "span_id": "def456",
  "service": "auth-service",
  "user_id": "user_789"
}
```

### Step 3: Distributed Tracing
```
Request → API Gateway → Auth Service → Database
   └─ trace_id: abc123
        ├─ span: api-gateway (100ms)
        ├─ span: auth-service (50ms)
        └─ span: db-query (20ms)
```

### Step 4: Symptom-Based Alerting
**Alert on user impact, not system metrics:**

| Bad (Cause-based) | Good (Symptom-based) |
|-------------------|---------------------|
| CPU > 80% | Error rate > 1% |
| Memory > 90% | P99 latency > 500ms |
| Disk > 80% | Success rate < 99% |

### Step 5: SLO Definition
```yaml
# Example SLO
- name: API Availability
  target: 99.9%
  window: 30d
  indicator: successful_requests / total_requests
  
- name: Latency
  target: 95%
  window: 30d
  indicator: requests_under_200ms / total_requests
```

## 3. Three Pillars

| Pillar | Purpose | Tools |
|--------|---------|-------|
| **Logs** | What happened | Axiom, Datadog Logs |
| **Metrics** | How much/how often | Prometheus, Datadog |
| **Traces** | Request flow | Jaeger, Honeycomb |

## 4. Principles

| Principle | Description |
|-----------|-------------|
| **No Orphan Traces** | Every request traceable end-to-end |
| **Contextual Logs** | Every log includes trace_id |
| **Cost-Aware** | Use sampling for high-traffic |
| **Alert Fatigue Prevention** | Only actionable alerts |

## 5. Downstream Integration

- Monitors deployments from **iac-provisioner**
- Feeds data to **root-cause-tracer** for RCA
- Validates SLOs for **risk-architect**