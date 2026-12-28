# Reusable Terraform module CI

Call .github/workflows/terraform-module.yaml at a reviewed commit SHA from a pull_request workflow in the module repository. Use contents: read, no inherited secrets, and an exact terraform_version (the example module needs 1.7+). Set module_path only for a nested module. Do not use pull_request_target for running PR code.

The six parallel checks (terraform-fmt, terraform-validate, terraform-test, tflint, checkov and gitleaks) run on separate GitHub-hosted Linux runners. Terraform initializes without a backend and runs validation and tests. Keep tests mocked and plan-only. Test files and provider binaries execute untrusted code, so keep runners disposable and free of cloud credentials.

TFLint uses bundled recommended rules. Checkov scans the module with local Terraform policies. Gitleaks scans the current repository files with redaction, excluding prior Git history. Scanner containers have read-only source mounts and no network while scanning. Image pulls and Terraform setup still need network access. Scanner versions use release tags. Verify and pin image digests before production rollout.

After the first caller run, require the displayed Module quality gate check and independent review in branch protection. Confirm a deliberately failing test blocks merging. Protect workflow files and security exceptions with owner review. The gate alone cannot enforce GitHub branch rules.

Apply Sentinel policies to actual Terraform Enterprise workspace plans. Check existing policy coverage and exceptions before adding policy sets. Start any new alarm destination rule in advisory mode, then enforce it after testing valid, invalid and unknown destinations.

## Trunk-based environments

For a repository with dev, staging and prod directories on main. The caller needs no scripts.

- terraform-workspace.yaml formats, validates, tests and scans all three directories.
- terraform-plan.yaml runs on pull requests. It plans an environment if its directory changed and posts the plan as a comment.
- terraform-deploy.yaml deploys one environment. With action plan it saves a plan. With action apply it deploys that saved plan, then tests the function, checks the alarm, and causes a real failure to prove the alarm fires and the alert arrives. It refuses to apply if the environment changed after the plan.

terraform-deploy.yaml runs against LocalStack, a simulated AWS inside the runner, so it needs no AWS account or secrets. The caller grants contents: read and actions: read. The version for real AWS and HCP Terraform is at e7252ded67310482c9e3986a7616071005cee0df.

terraform-plan.yaml needs workspaces that use the HCP CLI-driven workflow, the TFE_ORG variable and the TFE_PLAN_TOKEN secret. Skip it when HCP Terraform is connected to the repository, because HCP then plans pull requests itself.

## Branch promotion (previous design)

terraform-promote.yaml and terraform-drill.yaml need scripts in the calling repository and one branch per environment. Keep existing callers pinned to dd3c5866a82f495338447bc16c2c30240971675f.
