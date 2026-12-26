# Reusable Terraform module CI

Call .github/workflows/terraform-module.yaml at a reviewed commit SHA from a pull_request workflow in the module repository. Use contents: read, no inherited secrets, and an exact terraform_version (the example module needs 1.7+). Set module_path only for a nested module. Do not use pull_request_target for running PR code.

The six parallel checks (terraform-fmt, terraform-validate, terraform-test, tflint, checkov and gitleaks) run on separate GitHub-hosted Linux runners. Terraform initializes without a backend and runs validation and tests. Keep tests mocked and plan-only. Test files and provider binaries execute untrusted code, so keep runners disposable and free of cloud credentials.

TFLint uses bundled recommended rules. Checkov scans the module with local Terraform policies. Gitleaks scans the current repository files with redaction, excluding prior Git history. Scanner containers have read-only source mounts and no network while scanning. Image pulls and Terraform setup still need network access. Scanner versions use release tags. Verify and pin image digests before production rollout.

After the first caller run, require the displayed Module quality gate check and independent review in branch protection. Confirm a deliberately failing test blocks merging. Protect workflow files and security exceptions with owner review. The gate alone cannot enforce GitHub branch rules.

Apply Sentinel policies to actual Terraform Enterprise workspace plans. Check existing policy coverage and exceptions before adding policy sets. Start any new alarm destination rule in advisory mode, then enforce it after testing valid, invalid and unknown destinations.

## Shared workspace delivery

Call terraform-workspace.yaml with terraform_version to check dev, staging and prod. The optional environment input limits validation and tests to one root. Formatting, TFLint, Checkov and Gitleaks scan the whole checkout.

Call terraform-drill.yaml with stage set to dev, staging or prod for a read-only simulation. Set fail_stage to exercise the failure path. This workflow has no deployment job, environment secrets or OIDC permission.

Use terraform-promote.yaml exclusively for live promotion. Supply stage and a scoped TFE_READ_TOKEN on a protected push to main with ENABLE_DEPLOYMENTS=true. Only live callers grant contents read and id-token write. The deployment environment supplies the apply token, OIDC monitoring role and expected account and SNS topic.

Checkout uses the calling repository and revision. The caller owns scripts/promote.py, scripts/monitor.py, Terraform configuration, stage ordering, merge rules and environment protection. Review these scripts as privileged code. If this shared repository is private, allow the caller under Settings → Actions → General → Access.
