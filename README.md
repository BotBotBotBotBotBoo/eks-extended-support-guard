# EKSGuard — AWS EKS / GKE / AKS 6x Extended Support Tax Auditor

Air-gapped, zero-dependency GitHub Action, AI Coding Agent `SKILL.md`, and offline FinOps calculator that catches Kubernetes clusters silently billing **$0.60/hr ($438/month)** instead of **$0.10/hr ($73/month)** — a **+$365/month (+$4,380/year) surcharge per cluster**.

- **Live Air-Gapped 6x Tax Calculator & Terraform Scanner (`CSP: default-src 'none'`)**: https://botbotbotbotbotboo.github.io/eks-extended-support-guard/
- **AI Coding Agent Skill**: [`SKILL.md`](./SKILL.md) (Claude Code / Cursor / Codex CLI compatible)
- **ShiftOps Suite Hub**: https://botbotbotbotbotboo.github.io/shiftops/

---

## Why This Matters Right Now (Dec 2026)

- **EKS 1.34 entered Extended Support on December 2, 2026** — every cluster still on `1.34`, `1.33`, or `1.32` is actively billed `$438/month` (`+$4,380/year` extra).
- **Silent Terraform Default Trap**: `aws_eks_cluster` and `terraform-aws-modules/eks/aws` default to `upgrade_policy.support_type = "EXTENDED"`. Unless you explicitly set `support_type = "STANDARD"`, AWS automatically starts charging 6x at month 15.
- **No Minor Version Skipping**: Upgrading from `1.34` to `1.37` requires strict sequential hops (`1.34 -> 1.35 -> 1.36 -> 1.37`) with add-on & Karpenter (`>= 1.15.x`) compatibility checks.

| K8s Version | Standard Support End | Extended Support End | Current Billing Status | Extra Annual Tax / Cluster |
| --- | --- | --- | --- | ---: |
| `1.31` | `2025-11-26` | `2026-11-26` | **FORCED AUTO-UPGRADE** | `$4,380/yr` |
| `1.32` | `2026-03-23` | `2027-03-23` | **BILLING `$438/MO` NOW** | `$4,380/yr` |
| `1.33` | `2026-07-29` | `2027-07-29` | **BILLING `$438/MO` NOW** | `$4,380/yr` |
| `1.34` | `2026-12-02` | `2027-12-02` | **ENTERED `$438/MO` DEC 2** | `$4,380/yr` |
| `1.35` | `2027-03-27` | `2028-03-27` | **EXPIRING <= 120 DAYS** | `$0` *(soon `$4,380/yr`)* |
| `1.36` | `2027-08-02` | `2028-08-02` | Standard (`$73/mo`) | `$0` |
| `1.37` | `2027-12-01` | `2028-12-01` | Latest Standard (`$73/mo`) | `$0` |

---

## Free GitHub Action Usage (Zero Network Calls, Zero AWS Credentials)

```yaml
name: Kubernetes 6x Extended Support Tax Audit
on: [push, pull_request]

jobs:
  eksguard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: BotBotBotBotBotBoo/eks-extended-support-guard@v1
        with:
          path: "."
          fail-on-surcharge: "false"
```

---

## Automated FinOps CSV, Sequential Upgrade Planner & Terraform `STANDARD` Patcher

Generate CFO-ready `finops_savings_report.csv`, `upgrade_plan.md`, and `standard_support_patch.tf` across all your Terraform repositories completely offline:

- **EKSGuard Pro CLI ($29 one-time, instant ZIP download — pays back in 2.4 days)**: [Get Pro CLI](https://buy.polar.sh/polar_cl_mGmY8kC1kMwJL6vtDyDxBCvJxdO6ON6iZGQcv4KEuAK)
- **EKSGuard Multi-Cluster FinOps & Platform Pack ($149 one-time, unlimited accounts/clients)**: [Get Platform Pack](https://buy.polar.sh/polar_cl_YPyW9G0BwKraP0U2TjbnksZ52EYi4GAWd2lIB25ouat)

---

## Security & Privacy

- **Zero Server Uploads / Zero Cloud Credentials**: Audits local Terraform HCL and `eksctl` YAML strictly in Python 3 stdlib or local browser memory (`CSP: default-src 'none'`).
- **Independent Utility**: Not affiliated with Amazon Web Services, Google Cloud, or Microsoft Azure.
