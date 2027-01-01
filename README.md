<div align="center">

# 📏 multicloud-policy-as-code

### Policy as Code Across AWS, GCP and Azure

### Terraform · Checkov · OPA (Rego) · GitHub Actions · Keyless apply

[![Terraform](https://img.shields.io/badge/Terraform--IaC-844FBA?logo=terraform&logoColor=white)](https://www.terraform.io)
[![Google Cloud](https://img.shields.io/badge/Google%20Cloud--GCP-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com)
[![AWS](https://img.shields.io/badge/AWS--Amazon-FF9900?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com)
[![Azure](https://img.shields.io/badge/Azure--Microsoft-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Status](https://img.shields.io/badge/Status--Planned,%20not%20built%20yet-F59E0B)](#-status)

![Policy as Code Across AWS, GCP and Azure](docs/images/architecture.png)

</div>

---

## 🚧 Status

**Planned, not built yet.** The design and plan are ready. The rule set is still to be chosen.

---

## 🎯 What this project shows

Every pull request runs a Terraform plan and two policy checks. Only a clean plan is applied, so the same rules protect all three clouds.

- **Checks before deploy.** Checkov scans the code and OPA checks the plan.
- **Custom rules** written in Rego.
- **Blocked changes** shown as a PR comment.
- **One pipeline** applying to AWS, GCP and Azure with keyless login.
- **Sample resources** in each cloud that the rules protect.

---

## 🧭 Architecture

The diagram above is the planned design. The flow, step by step:

1. A developer opens a pull request with a Terraform change.
2. GitHub Actions runs terraform plan and saves the JSON plan.
3. Checkov and OPA check the plan against the policies.
4. If a rule fails, the change is blocked and the reasons appear on the pull request.
5. If all rules pass, terraform apply runs and creates the resources in the three clouds.

> The diagram is a first version. It will be updated as each phase is built and tested.

---

## 🗺️ Build plan

| # | Phase | Effort | Done |
|---|---|---|---|
| 0 | Repo, Terraform layout, OIDC to three clouds | 1 day | ⬜ |
| 1 | Sample resources in each cloud | 0.5 day | ⬜ |
| 2 | Checkov in the pipeline | 0.5 day | ⬜ |
| 3 | OPA rules in Rego | 1 day | ⬜ |
| 4 | Blocked and passing PR demos | 0.5 day | ⬜ |
| 5 | Docs | 0.5 day | ⬜ |

Total: about 3 to 4 days of build plus documentation. Each phase ends with a check and screenshots.

---

## 📁 Repository structure

Planned layout. Folders appear as each phase is built.

```text
multicloud-policy-as-code/
├── README.md
├── HANDOFF.md
├── .github/
│   └── workflows/        Terraform plan and apply, one per cloud
├── terraform/
│   ├── aws/          sample S3 bucket
│   ├── gcp/          sample Cloud Storage bucket
│   └── azure/        sample storage account
├── policies/
│   ├── checkov/      custom Checkov checks
│   └── opa/          Rego rules
├── scripts/              checks and tests
└── docs/
    ├── images/           architecture.svg, architecture.png
    ├── runbooks/         one short runbook per phase
    └── snapshots/
        ├── aws/
        ├── azure/
        └── gcp/
```

---

## 💰 Cost and cleanup

Almost free, because the sample resources are tiny. Build it in one or two days and destroy it each evening with `terraform destroy`. The Azure trial credit usually ends 30 days after sign-up, so start early. Costs below are estimates to check with the pricing calculators.

---

## 📚 More

- [HANDOFF.md](HANDOFF.md): the agreed plan, constraints and open decisions for this project
- Medium article: to be written after the build
- Screenshots are kept in `docs/snapshots/` in one folder per cloud
