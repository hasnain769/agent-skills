---
name: iac-provisioner
description: Manages cloud infrastructure using Terraform or Pulumi. Sets up environments (Dev/Staging/Prod) and handles state management.
---

# IaC Provisioner

## 1. Trigger Criteria

- `ARCHITECTURE.md` approved and code verified
- User says "deploy to AWS", "set up staging", "provision infrastructure"
- Keywords: "Terraform", "Pulumi", "deploy", "infrastructure", "cloud"

## 2. Provisioning Protocol

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ State Init      │────▶│ Resource Declare│────▶│     Plan        │
│ (Remote Backend)│     │ (From ARCH.md)  │     │ (Preview)       │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
┌─────────────────┐     ┌─────────────────┐             │
│ Export Outputs  │◀────│     Apply       │◀────────────┘
│(DEPLOYMENT.md)  │     │(User Confirmed) │
└─────────────────┘     └─────────────────┘
```

### Step 1: State Initialization
```hcl
terraform {
  backend "s3" {
    bucket = "myapp-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
  }
}
```

### Step 2: Resource Declaration
From ARCHITECTURE.md, declare:
- Networking (VPC, subnets, security groups)
- Compute (EC2, ECS, Lambda)
- Database (RDS, DynamoDB)
- Storage (S3, EFS)

### Step 3: Validation & Plan
```bash
terraform plan -out=tfplan
# Show user exactly what will be created/modified/destroyed
```

### Step 4: Apply (Requires Confirmation)
> ⚠️ **SAFETY**: Never apply without explicit user confirmation

```bash
terraform apply tfplan
```

### Step 5: Export Outputs
Save to `docs/DEPLOYMENT_INFO.md`:
- API URLs
- Database endpoints
- Connection strings (secrets to vault)

## 3. Environment Strategy

| Environment | Workspace | Purpose |
|-------------|-----------|---------|
| `dev` | terraform workspace dev | Development |
| `staging` | terraform workspace staging | Pre-prod testing |
| `prod` | terraform workspace prod | Production |

## 4. Principles

| Principle | Description |
|-----------|-------------|
| **Immutable** | Never manual console changes |
| **Isolated** | Separate state per environment |
| **Version Controlled** | All IaC in git |
| **Safety First** | Warnings on destructive ops |

## 5. Downstream Integration

- Reads from **architecture-blueprinter** for resource specs
- Feeds outputs to **observability-engineer** for monitoring
- Triggers **e2e-automation-master** for smoke tests