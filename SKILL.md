---
name: eks-extended-support-guard
description: Air-gapped FinOps and platform audit skill for AWS EKS, Google GKE, and Azure AKS 6x Extended Support surcharges ($438/month vs $73/month, +$4,380/year per cluster). Use when auditing Terraform/eksctl Kubernetes versions (1.31-1.37), silent EXTENDED support_type defaults, or Karpenter upgrade skew.
---

# EKS / GKE / AKS 6x Extended Support Tax Audit Skill

Use this zero-dependency offline skill to audit Terraform, Terragrunt, and `eksctl` repositories for clusters silently paying (or approaching) the **6x Extended Support surcharge** (`$0.60/hr = $438/month` vs `$0.10/hr = $73/month`, an extra `+$365/month` = `+$4,380/year` per cluster).

## Verified 2026-2027 EKS Lifecycle Cutoffs

- **Kubernetes 1.31**: Extended support ended `2026-11-26` (forced auto-upgrade).
- **Kubernetes 1.32**: Billing `$438/month` now; forced auto-upgrade `2027-03-23`.
- **Kubernetes 1.33**: Billing `$438/month` since `2026-07-29`.
- **Kubernetes 1.34**: Entered `$438/month` Extended Support on **`2026-12-02`**.
- **Kubernetes 1.35**: Standard support ends `2027-03-27` (upgrade within 120 days to avoid `$438/mo`).
- **Kubernetes 1.36 / 1.37**: Standard support (`$73/month`).

## Step 1: Run the Offline Read-Only Auditor

```bash
python3 -B scripts/audit_k8s_extended_support.py --path . --json-out ./eks_extended_support_audit.json
```

This zero-network Python 3 stdlib script detects:
1. Every EKS (`aws_eks_cluster`, `terraform-aws-modules/eks/aws`), GKE (`google_container_cluster`), and AKS (`azurerm_kubernetes_cluster`) version pinned to `1.31`-`1.37`.
2. **Silent Terraform `EXTENDED` Default Trap**: EKS clusters omitting `upgrade_policy { support_type = "STANDARD" }` automatically roll into `$438/mo` billing at month 15.
3. **Karpenter Skew Trap**: Karpenter `< 1.15.x` blocks safe upgrades to Kubernetes `1.37`.

## Step 2: Remediation Checklist

1. Never skip minor Kubernetes versions — step sequentially (`1.34 -> 1.35 -> 1.36 -> 1.37`).
2. Upgrade in strict order: **Control Plane -> Managed Add-Ons (`vpc-cni`, `coredns`, `kube-proxy`, `aws-ebs-csi-driver`, Karpenter `>= 1.15.x`) -> Managed Node Groups**.
3. Explicitly lock Terraform to Standard Support so AWS cannot silently bill `$438/month`:
   ```hcl
   upgrade_policy {
     support_type = "STANDARD"
   }
   ```

## Step 3: Multi-Cluster FinOps CSV & Upgrade Runbook Generation

For automated generation of CFO-ready `finops_savings_report.csv`, `upgrade_plan.md`, and `standard_support_patch.tf` across multi-cluster repositories, see the **EKSGuard Pro CLI ($29)** and **Multi-Cluster Platform Pack ($149)** in `README.md`.
