# workflows
Reusable GitHub Actions Workflows

## tofu-run

Runs OpenTofu for one or more workspaces: plan + gated apply on `main`, optional plans on pull requests. State lives in `s3://brightnetwork-tofu-state/<ws>/terraform.tfstate` (tools account, eu-west-1), encrypted client-side by OpenTofu.

### Caller

```yaml
name: "tofu"

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions: {}

jobs:
  tofu:
    permissions:
      actions: read # approvers in apply records, pending-apply warning on PR plans
      contents: read
      id-token: write # AWS OIDC
      pull-requests: write # PR plan comments
    uses: brightnetwork/workflows/.github/workflows/tofu-run.yml@main
    with:
      workspaces: '{"tools": {"aws_account_id": "661775865243", "working_directory": "."}}'
    secrets:
      TOFU_STATE_PASSPHRASE: ${{ secrets.TOFU_STATE_PASSPHRASE }}
      TOFU_SECRET_VARS: ${{ secrets.TOFU_SECRET_VARS }} # optional
      TOFU_MODULES_SSH_KEY: ${{ secrets.TOFU_MODULES_SSH_KEY }} # optional
```

Inputs:

- `workspaces` (required): JSON object `<ws> -> {aws_account_id, working_directory, var_file, branch}`. `<ws>` matches `^[a-z0-9-]{1,40}$`, `aws_account_id` is a 12-digit string, `working_directory` is relative (default `.`), `var_file` is an optional `.tfvars` path relative to `working_directory`, passed to every plan of that workspace (non-secret per-workspace values), `branch` is the branch the workspace plans and applies from (default `main`), e.g. `staging` for a staging workspace.
- `tofu_version`: exact OpenTofu version (default pinned in the workflow).

Optional secrets:

- `TOFU_SECRET_VARS`: tfvars content for sensitive variables, set on each `tf-<ws>*` environment like the passphrase. Written outside the checkout and passed with `-var-file` to plans only; the encrypted plan carries the values to apply. Declare those variables `sensitive = true` so plan output masks them.
- `TOFU_MODULES_SSH_KEY`: private key of a read-only deploy key, for `git@github.com:...` module sources (repo or environment secret). Used by `tofu init` in plan jobs only; modules travel to apply inside the bundle. A deploy key only opens one repository: for several, put one key per repository, each preceded by a `repo: <owner>/<name>` line:

  ```
  repo: brightnetwork/terraform-modules
  <terraform-modules deploy key, OpenSSH private key format>
  repo: brightnetwork/terraform-fivetran
  <terraform-fivetran deploy key, OpenSSH private key format>
  ```

The passphrase secret only exists in the `tf-<ws>*` environments, but GitHub still requires the caller to pass it by name: each job then reads the value of its own environment.

The OpenTofu code declares an empty `backend "s3" {}` and no `encryption` block: backend (bucket, key, region, S3 lockfile) and encryption (pbkdf2 + aes_gcm, state and plan enforced, via `TF_ENCRYPTION`) are injected by the workflow.

### Events

- `pull_request`: for workspaces with PR plans enabled whose `branch` is the PR's base branch, `tofu plan -lock=false` in environment `tf-<ws>-pr` with role `tofu-<ws>-pr-plan`, then one comment per workspace, posted with `brightnetwork/add-gh-comment` (replaced on each run): resources grouped by action (destroy, replace, create, update, import) with each diff collapsible, a warning when that branch has an apply waiting for approval on that workspace (its changes show up in the PR plan too), and a link to the full plan artifact. Plan and logs go to `runs/<ws>/pr/<run_id>-<attempt>/`.
- `push` / `workflow_dispatch`: only the workspaces whose `branch` is the pushed branch (refused if none). `plan` in `tf-<ws>-plan` (role `tofu-<ws>-plan`) uploads the checkout, `.terraform` and the encrypted `tfplan` as `runs/<ws>/main/<run_id>-<attempt>/bundle.tar.gz`, with `plan.txt`, logs and `meta.json`. If there are changes, `apply` waits for approval on `tf-<ws>`, checks the bundle sha256 against the plan job's value, runs `tofu apply tfplan` with role `tofu-<ws>-apply` and records the log and approvers (`apply-meta.json`).

Plan/apply runs are serialized per workspace (`tofu-<ws>` concurrency group); PR plans are cancelled by newer pushes to the same PR.

### Per-repo setup

- Environments `tf-<ws>-plan`, `tf-<ws>` and (if PR plans are on) `tf-<ws>-pr`, plus the `TOFU_PR_PLAN` repo variable, are managed in the `brightnetwork/github` repo.
- `TOFU_PR_PLAN`: JSON object `<ws> -> "off" | "auto" | "approval"`, e.g. `{"tools": "off"}`. Missing workspaces default to `off`. `approval` adds required reviewers on `tf-<ws>-pr`.
- `TOFU_STATE_PASSPHRASE`: set by hand on each environment of the workspace (same value on the 3, one value per workspace), never in Terraform/OpenTofu:

  ```sh
  pass=$(openssl rand -base64 32)
  for env in tf-tools-plan tf-tools tf-tools-pr; do
    gh secret set TOFU_STATE_PASSPHRASE --repo brightnetwork/<repo> --env "$env" --body "$pass"
  done
  ```

  At least 16 printable ASCII chars, without `"`, `\`, `$`, `{` or `}`. Losing it means losing the state: keep a copy in the password manager.
- IAM roles `tofu-<ws>-plan`, `tofu-<ws>-apply`, `tofu-<ws>-pr-plan` in the workspace's account.

### Security model

- AWS access through OIDC only. Roles trust this workflow file on `main` (`job_workflow_ref`), the repository and the environment; plan and apply roles also require `ref = refs/heads/main`. PR plans get a read-only role that cannot take the state lock or write `main` run records.
- Apply needs a reviewer on `tf-<ws>` (any approver, including whoever merged; no admin bypass) and only applies the exact bundle that was planned (sha256 passed between jobs through GitHub, not S3).
- The state bucket only holds ciphertext: the passphrase lives in GitHub environment secrets and never reaches AWS.
- PR comments are posted by a separate job with `pull-requests: write` and no AWS access.
