# HANDOFF: Policy-as-Code Landing Zone across three clouds

Attach or paste this file at the start of a new chat. Nothing in this project has been built yet unless stated. It holds the agreed direction, the constraints and the open decisions, so the new chat can start from the plan instead of from zero.

- Repo: `multicloud-policy-as-code` (GitHub `bikram-singh`, local `D:\DevOps\1_Bikram\GitHub-Repos-Final\multicloud-policy-as-code`)
- Suggested GCP project ID: `multicloud-policy-as-code` (IDs are global, 6 to 30 characters; add a suffix if taken)
- Suggested Medium title: Policy as Code Across Three Clouds: Guardrails With Terraform, Checkov and OPA
- Estimated effort: 2 to 3 days

## Goal

One Terraform baseline that creates the same kind of resources on GCP, AWS and Azure, with automated guardrails that reject non-compliant changes before they are applied.

## Architecture idea

```
 Pull request --> GitHub Actions --> terraform plan --> Checkov + OPA (Conftest) on the plan
                                                  | pass                     | fail
                                                  v                          v
                                      apply to GCP / AWS / Azure     PR blocked with a clear message
```

- Baseline modules per cloud: storage bucket or container, a network rule, a small VM.
- Guardrail examples: no public buckets, encryption on, no `0.0.0.0/0` on admin ports, required labels or tags, allowed regions only.
- Native controls as a second layer where possible: GCP Organization Policy (on the project or folder), Azure Policy (at subscription level). For AWS do not use Organizations or service control policies, because the management account must not be used; use IAM permission boundaries and AWS Config managed rules if needed.

## Phases and effort

| Phase | What | Effort |
|---|---|---|
| 0 | Repo skeleton, remote state, GitHub Actions with OIDC to all three clouds | 0.5 day |
| 1 | Terraform baseline modules for the three clouds | 0.5 to 1 day |
| 2 | Checkov in the pipeline with custom checks | 0.5 day |
| 3 | OPA or Conftest policies on the plan JSON (tags, regions, naming) | 0.5 day |
| 4 | Native layer: GCP Org Policy and Azure Policy assignments | 0.5 day |
| 5 | Demo: a bad pull request fails, a fixed one passes and applies | 0.25 day |
| Docs | Word guide, README, diagram, article | about 1 day, spread across phases |

## Cost

Almost nothing: the demo resources are tiny and short-lived.

## Verify at the start

- Whether a GCP project is needed at all. It is needed for the Org Policy part and for state storage; a very small project is enough.
- Which Checkov and OPA versions and policy sets to pin.

## Evidence for the article

A failing pull request with the policy message, the same change fixed and passing, and the three clouds' resources created from one pipeline.

## Open decisions

- Checkov only, OPA only, or both (suggest both: Checkov for breadth, OPA for custom company rules).
- Whether to include the native Org Policy and Azure Policy layer.

## Common context (same in every repo handoff)

### Who

- Bikram, GCP Infrastructure and DevOps Lead at Wipro, Gurgaon. Builds hands-on projects, each with a GitHub repo, a local Word guide and a Medium article. GitHub user `bikram-singh`. Domain `gcpcloudhub.in` (DNS in Cloud DNS).
- Has free-tier AWS and Azure accounts (created around 25 Dec 2026) and a GCP organization.
- Done before (reuse as background): AWS to GCP migration, multi-cloud DNS hub (do not change that finished repo), HA VPN to Azure with BGP, NCC lab.

### Hard constraints

- Never touch the AgentOps projects (`gcp-agentops-platform-1`, `gcp-agentops-sandbox-1`, platform SVC 1). Never delete them or unlink their billing. The AgentOps URLs (`agentops.gcpcloudhub.in`, `admin.agentops.gcpcloudhub.in`) must stay live.
- The GCP billing account allows only a limited number of linked projects and all slots are in use. To get a slot: finish the running project, delete its GCP project and unlink billing (as done for `aws-to-gcp-mig`), or request another quota increase (approved the same day last time). One lab project at a time.
- Do not use the AWS management account. Keep the AWS account itself after the project.
- Destroy everything when done (Terraform destroy), ideally each evening. Keyless auth only (Workload Identity Federation for GitHub Actions). Never commit `tfplan`, `terraform.tfvars`, `backend.tf` or keys.
- Ask before anything expensive or irreversible. Create nothing until the plan is agreed.

### How Bikram wants to be helped

- Step by step, one step at a time, with terms explained (newer to AWS and Azure).
- Console work: numbered steps saying exactly where to click, plus the arrow click path (for example Billing and Cost Management → Data Exports → Create).
- Commands: ONE single combined block, one command per line, labelled with the terminal it is for. Interactive prompts in their own block. No `gcloud auth login` each time.
- If a block needs a file or zip, send the file FIRST and tell him to save it in the repo root; zips never include `.gitignore` or README. PowerShell commands assume the zip is in the repo root.
- Keep a running Word guide (local, git-ignored, never in the repo or zips), updated at every step without being reminded: plain SOP, short why, numbered clicks, a check.
- Screenshots: he sends them in chat; file them under `docs/snapshots/<aws|azure|gcp>`, originals, unedited; drop wrong or irrelevant ones.
- Medium article: both `.md` and `.html`, emoji, architecture diagram, ASCII diagram, real service logos (icon folders `GCP-svg-icons`, `AWS-svg-icons`, `Azure-svg-icons` under `D:\DevOps\1_Bikram\`).
- Finish each project in 3 to 4 days at most. Show a preview and get approval before visual or design changes.

### Pipeline (how we proceed)

| # | Project (repo) | Status | Azure-credit heavy? |
|---|---|---|---|
| 1 | Azure to GCP migration (`azure-to-gcp-migration`) | In progress | Yes |
| 2 | Multi-cloud FinOps dashboard (`gcp-multicloud-finops`) | In progress | No |
| 3 | GCP as a transit hub (`gcp-multicloud-transit-hub`) | Queued | Yes (Azure VPN gateway) |
| 4 | Multi-cloud Kubernetes fleet (`gcp-multicloud-k8s-fleet`) | Queued | Yes (AKS) |
| 5 | Multi-cloud DR and failover (`gcp-multicloud-dr-failover`) | Queued | Yes |
| 6 | Messaging bridge (`gcp-multicloud-messaging-bridge`) | Queued | Yes (Service Bus) |
| 7 | Single identity (`gcp-multicloud-identity-federation`) | Queued | Light |
| 8 | Security log lake (`gcp-multicloud-security-lake`) | Queued | Light |
| 9 | Observability (`gcp-multicloud-observability`) | Queued | Light |
| 10 | Gemini gateway (`gcp-multicloud-gemini-gateway`) | Queued | No |
| 11 | Database CDC to BigQuery (`gcp-multicloud-cdc-bigquery`) | Queued | No (AWS RDS) |
| 12 | Policy-as-code (`multicloud-policy-as-code`) | Queued | No |

Order rule: Azure-credit-heavy projects first (the Azure trial credit usually ends 30 days after sign-up; if the account was created on 25 Dec 2026, that is about 24 Jan 2027). AWS and GCP-only projects come after. Realistically 4 to 6 of these will fit in the time; do them one at a time.

### How to start in the new chat

1. Attach this file and say which project you are starting.
2. Confirm names and the open decisions below.
3. Get a plan (architecture, order of steps, cost safeguards) and approve it.
4. Build step by step; the Word guide, screenshots and README grow with each step.
5. Write the article, then destroy the lab and free the GCP project slot.
