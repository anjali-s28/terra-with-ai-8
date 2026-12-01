# Terraform AI AIOps Pipeline

Automated review of Terraform changes **before** they reach AWS. Every pull request is validated, linted, security-scanned, cost-estimated and then reviewed by a local AI model (Ollama). The report is posted as a PR comment and sent to Slack. Production deploys need manual approval, and a daily drift check catches manual changes made outside Terraform.

> **AI explains the risk. Security tools enforce the risk. Humans approve production. Terraform applies only after approval.**

## How it works

```mermaid
flowchart LR
    A[Pull request] --> B[fmt + validate]
    B --> C[TFLint]
    C --> D[Checkov]
    D --> E[terraform plan]
    E --> F[Infracost - optional]
    F --> G[AI review with Ollama]
    G --> H[PR comment + Slack report]
    H --> I{Merge to main}
    I --> J[Manual run: Production Apply]
    J --> K[Approval via GitHub Environment]
    K --> L[terraform apply]
    M[Daily drift detection] -.-> N[Slack alert if drift]
```

## Tech stack

| Tool | Purpose |
|---|---|
| Terraform | AWS infrastructure provisioning |
| GitHub Actions | CI/CD automation |
| Self-hosted runner (EC2) | Runs the workflows, next to Ollama |
| AWS S3 backend | Remote Terraform state with native locking |
| TFLint | Terraform code quality checks |
| Checkov | Security and compliance scanning |
| Infracost | Cloud cost estimation (optional) |
| Ollama (`llama3.2:3b`) | Local AI review engine |
| Python | AI review and Slack scripts |
| Slack webhook | Sends reports to the DevOps team |

## What gets deployed

A small, Checkov-friendly AWS network in `ap-south-1`: VPC (DNS enabled), private subnet, internet gateway, route table and association, a locked-down default security group, a web security group (SSH and HTTP only from `my_ip`, HTTPS-only egress) and a network interface.

## Repository structure

```text
.
├── .github/workflows/
│   ├── terraform-pr-review.yml        # PR checks + AI review + Slack + PR comment
│   ├── terraform-prod-apply.yml       # Manual production apply (needs approval)
│   ├── terraform-drift-detection.yml  # Daily drift check (03:30 UTC) + manual run
│   ├── terraform-destroy.yml          # Manual destroy for dev or prod
│   └── terraform-ai.yml               # Legacy Phase 1 workflow (disabled)
├── ai/
│   ├── ai_review.py                   # Builds the prompt and calls Ollama
│   └── slack_send.py                  # Posts the report to Slack
├── envs/
│   ├── dev.tfvars
│   └── prod.tfvars
├── main.tf  variables.tf  outputs.tf  provider.tf
├── backend.tf  backend-dev.hcl  backend-prod.hcl
├── .tflint.hcl  .checkov.yml
├── terraform.tfvars                   # Legacy Phase 1 values (unused, envs/ is used)
├── requirements.txt
└── .terraform.lock.hcl
```

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| Terraform PR AI Review | Pull request, push to `main` | init, fmt, validate, TFLint, Checkov, plan, Infracost, AI review. Posts to Slack and the PR, then fails the run if TFLint or Checkov found issues |
| Terraform Production Apply | Manual | Plans and applies `envs/prod.tfvars` after a reviewer approves the `production` environment |
| Terraform Drift Detection | Daily at 03:30 UTC, manual | `terraform plan -detailed-exitcode` on prod. AI review of the drift, Slack alert only if drift is found |
| Terraform Destroy | Manual (choose `dev` or `prod`) | Shows the destroy plan, sends a Slack warning, then destroys. Uses the `development` or `production` environment |

The original Phase 1 workflow (`Terraform AI Review`, `terraform-ai.yml`) is **disabled**. It was replaced by the PR review workflow above and is kept only for history.

## Requirements

- **Terraform 1.10 or newer.** `backend.tf` enforces `>= 1.10.0, < 2.0.0` because the backend files use `use_lockfile` (S3 native state locking).
- Python 3 with the packages in `requirements.txt` (`openai`, `requests`, `checkov`).
- Ollama with the `llama3.2:3b` model, TFLint, and AWS CLI v2 on the runner.

## Setup

### 1. AWS
- Create a private S3 bucket with **versioning** enabled and put its name in `backend-dev.hcl` and `backend-prod.hcl`.
- Launch the runner: Amazon Linux 2023, `t2.xlarge` (16 GB RAM is required for Ollama), 50 GB volume, with an IAM role attached.

### 2. Runner (EC2)
```bash
sudo dnf install -y git unzip python3 python3-pip
# Terraform 1.10+ (HashiCorp repo), AWS CLI v2, then Ollama:
curl -fsSL https://ollama.com/install.sh | sh
sudo systemctl enable --now ollama
ollama pull llama3.2:3b
```
Register it as a GitHub self-hosted runner (Settings → Actions → Runners), labels `self-hosted, linux, x64`.

### 3. GitHub
**Variables** (Settings → Secrets and variables → Actions → Variables)

| Name | Value |
|---|---|
| `TF_ENV` | `prod` (the PR workflow uses it to pick `envs/<env>.tfvars` and `backend-<env>.hcl`) |
| `OLLAMA_MODEL` | `llama3.2:3b` |
| `OLLAMA_BASE_URL` | `http://localhost:11434/v1` |
| `PYTHON_BIN` | `python3` |

**Secrets**

| Name | Required | Purpose |
|---|---|---|
| `SLACK_WEBHOOK_URL` | Yes | Slack reports |
| `INFRACOST_API_KEY` | No | Cost estimate (skipped when missing) |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Only without an EC2 IAM role | AWS access |

**Environments** (Settings → Environments): create `production` with **Required reviewers**, and `development`.

## Run locally (on the runner)

```bash
pip install -r requirements.txt   # the workflows install these inline, so this is for local runs

terraform init -backend-config=backend-dev.hcl   # add -reconfigure when switching env
terraform fmt -recursive
terraform validate
terraform plan -var-file=envs/dev.tfvars -out=tfplan
terraform show -no-color tfplan > tfplan.txt

python3 ai/ai_review.py > ai-report.txt
cat ai-report.txt

export SLACK_WEBHOOK_URL="<your webhook>"
python3 ai/slack_send.py
```

## Test drift detection

Add a tag to the security group in the AWS console, then run **Terraform Drift Detection** from the Actions tab. You should get a Slack alert.

## Security notes

- `.checkov.yml` skips `CKV2_AWS_11` (VPC Flow Logs) to keep the demo simple. Enable flow logs for real production use.
- `envs/dev.tfvars` intentionally allows `0.0.0.0/0` so the scanners and the AI have something to flag. Set `my_ip` in `envs/prod.tfvars` to your own `/32`.
- State files, plan output, reports and `.env` are git-ignored.
- Never commit webhook URLs, tokens or AWS keys. Use GitHub Secrets.
