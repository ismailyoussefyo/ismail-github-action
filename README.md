# Reusable Terraform module CI

Call .github/workflows/terraform-module.yaml at a reviewed commit SHA from a pull_request workflow in the module repository. Use contents: read, no inherited secrets, and an exact terraform_version (the example module needs 1.7+). Set module_path only for a nested module. Do not use pull_request_target for running PR code.

The six parallel checks (terraform-fmt, terraform-validate, terraform-test, tflint, checkov and gitleaks) run on separate GitHub-hosted Linux runners. Terraform initializes without a backend and runs validation and tests. Keep tests mocked and plan-only. Test files and provider binaries execute untrusted code, so keep runners disposable and free of cloud credentials.

TFLint uses bundled recommended rules. Checkov scans the module with local Terraform policies. Gitleaks scans the current repository files with redaction, excluding prior Git history. Scanner containers have read-only source mounts and no network while scanning. Image pulls and Terraform setup still need network access. Scanner versions use release tags. Verify and pin image digests before production rollout.

After the first caller run, require the displayed Module quality gate check and independent review in branch protection. Confirm a deliberately failing test blocks merging. Protect workflow files and security exceptions with owner review. The gate alone cannot enforce GitHub branch rules.

Apply Sentinel policies to actual Terraform Enterprise workspace plans. Check existing policy coverage and exceptions before adding policy sets. Start any new alarm destination rule in advisory mode, then enforce it after testing valid, invalid and unknown destinations.

## Branch promotion

Call terraform-workspace.yaml with terraform_version for one Terraform root.
Use terraform-drill.yaml for offline simulation. For live pushes call terraform-promote.yaml
on dev, staging or main for dev, staging or prod respectively. Pass dev_sha and dev_run_id
to staging and production. Production also requires staging_sha and staging_run_id.
Use verified_run only after a successful workflow. The caller supplies scripts/promote.py,
scripts/monitor.py and scripts/drill.py. Scope TFE_READ_TOKEN to reads and each protected
environment's TFE_APPLY_TOKEN to its own workspace. Pin older callers until migrated.
