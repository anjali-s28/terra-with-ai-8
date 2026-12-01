# Terraform AI AIOps Pipeline

![Terraform](https://img.shields.io/badge/Terraform-1.10%2B-5C4EE5?logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazonaws&logoColor=white)
![Ollama](https://img.shields.io/badge/AI-Ollama-000000)

**A reviewer that reads every Terraform change before AWS does.**

Each pull request is validated, linted, security-scanned and cost-estimated. A local AI model (Ollama) then turns the plan and tool output into a plain-language risk report, which lands in the pull request and in Slack. Production deploys wait for a human, and a daily drift check catches changes made outside Terraform.

> AI explains the risk. Security tools enforce it. Humans approve production. Terraform applies only after approval.

## Pipeline

```mermaid
flowchart LR
    A[Pull request] --> B[fmt + validate]
    B --> C[TFLint + Checkov]
    C --> D[terraform plan]
    D --> E[Infracost]
    E --> F[AI review]
    F --> G[PR comment + Slack]
    G --> H{Merge}
    H --> I[Manual prod apply]
    I --> J[Approval gate]
    K[Daily drift check] -.-> L[Slack alert]
```

## What the AI report contains

Risk score (Low to Critical), summary of planned changes, key resources, security, cost and best-practice findings with recommendations, an approve or reject verdict for production, and a beginner-friendly explanation.

## Stack

| Layer | Tools |
|---|---|
| Infrastructure | Terraform, AWS, S3 remote state with native locking |
| Automation | GitHub Actions on a self-hosted EC2 runner |
| Quality and security | TFLint, Checkov, Infracost (optional) |
| AI and alerts | Ollama (`llama3.2:3b`), Python, Slack webhook |

## Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `terraform-pr-review.yml` | Pull request, push to `main` | Full review pipeline. Fails the run if TFLint or Checkov find issues |
| `terraform-prod-apply.yml` | Manual | Plan and apply to prod after `production` environment approval |
| `terraform-drift-detection.yml` | Daily 03:30 UTC, manual | Detects drift, AI review, Slack alert only when drift exists |
| `terraform-destroy.yml` | Manual (`dev` or `prod`) | Shows destroy plan, warns on Slack, then destroys |

`terraform-ai.yml` is the original Phase 1 workflow. It is disabled and kept for history.

## Repository layout

```text
terraform-aiops-pipeline/
├── .github/
│   └── workflows/
│       ├── terraform-pr-review.yml
│       ├── terraform-prod-apply.yml
│       ├── terraform-drift-detection.yml
│       └── terraform-destroy.yml
├── ai/
│   ├── ai_review.py
│   └── slack_send.py
├── envs/
│   ├── dev.tfvars
│   └── prod.tfvars
├── screenshots/
│   ├── 00-all-workflows.png
│   ├── 01-runner-online.png
│   ├── 02-ec2-runner.png
│   ├── 03-slack-ai-report.png
│   ├── 04-prod-apply-runs.png
│   ├── 05-aws-vpc.png
│   ├── 06-aws-subnet.png
│   ├── 07-aws-security-groups.png
│   ├── 08-s3-state-bucket.png
│   ├── 09-drift-detection-run.png
│   └── 10-drift-ai-report.png
├── main.tf
├── variables.tf
├── outputs.tf
├── provider.tf
├── backend.tf
├── backend-dev.hcl
├── backend-prod.hcl
├── .tflint.hcl
├── .checkov.yml
├── .terraform.lock.hcl
├── requirements.txt
└── README.md
```

## Getting started

**Requirements:** Terraform 1.10+ (`backend.tf` enforces it for `use_lockfile`), Python 3, Ollama with `llama3.2:3b`, TFLint, AWS CLI v2. The runner is Amazon Linux 2023 on `m7i-flex.large` (16 GB RAM) with an IAM role.

1. Create a private, versioned S3 bucket and set its name in `backend-dev.hcl` and `backend-prod.hcl`.
2. Register the EC2 instance as a self-hosted runner with labels `self-hosted, linux, x64`.
3. Add these in **Settings > Secrets and variables > Actions**:

| Type | Name | Value |
|---|---|---|
| Variable | `TF_ENV` | `prod` |
| Variable | `OLLAMA_MODEL` | `llama3.2:3b` |
| Variable | `OLLAMA_BASE_URL` | `http://localhost:11434/v1` |
| Variable | `PYTHON_BIN` | `python3` |
| Secret | `SLACK_WEBHOOK_URL` | your Slack webhook |
| Secret | `INFRACOST_API_KEY` | optional |

4. Under **Settings > Environments**, create `production` (with required reviewers) and `development`.

## Run locally

```bash
pip install -r requirements.txt
terraform init -backend-config=backend-dev.hcl
terraform plan -var-file=envs/dev.tfvars -out=tfplan
terraform show -no-color tfplan > tfplan.txt
python3 ai/ai_review.py > ai-report.txt
```

## Design notes

- `CKV2_AWS_11` (VPC Flow Logs) is skipped in `.checkov.yml` to keep the demo simple. Enable it for real production.
- `envs/dev.tfvars` allows `0.0.0.0/0` on purpose, so the scanners and the AI have something to catch. Set `my_ip` in `envs/prod.tfvars` to your own `/32`.
- Never commit webhook URLs, tokens or AWS keys. Use GitHub Secrets.
