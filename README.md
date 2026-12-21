# AWS access management

This repository controls how people in our AWS Organization can create and use
IAM roles. It lets users of IAM Identity Center permission sets (for example
`PowerUserAccess`) create the IAM roles their workloads need, such as EC2
instance roles, ECS task roles and CI roles, without being able to give
those roles, or themselves, more access than the platform team allows.

- **Account assignments.** Which groups and users get which permission set, in
  which OUs and accounts. An OU covers every account beneath it, including
  accounts added later.

Wherever a delegation's permission set is assigned, it also sets up:

- **Delegations.** Each delegation gives one or more permission sets the right
  to create IAM roles, policies and instance profiles under a naming prefix
  (for example `app-`), but only with a **role boundary** attached. The
  boundary caps what those roles can ever do. A delegation can also cap the
  permission set's own sessions with a **permission-set boundary**.
- **Platform roles.** Roles that need more than any boundary allows (by default
  the EKS cluster and node roles) are created centrally. Users can pass them to
  the services that need them, but can't change them.
- **GitHub Actions OIDC provider** in every account, so teams can give their
  workflows AWS access without long-lived keys.
- **Guardrails** (resource control policies on those OUs and accounts): only approved GitHub
  organizations can use the GitHub OIDC provider, roles can't be assumed
  from AWS accounts outside the organization, and Terraform deploy roles
  (`infra-`) can only be assumed by approved GitHub Actions deploy jobs.

Changes are made by pull request. A GitHub Actions workflow plans every pull
request and, after merge and an approver's sign-off, applies the change.

**Who should read what:**

| You are | Read |
|---|---|
| Setting this up in a new organization | [One-time setup](#one-time-setup) |
| Changing assignments, policies, delegations or accounts | [Day-to-day operations](#day-to-day-operations) |
| Looking up what a component or setting does | [Components and configuration](#components-and-configuration) |
| A developer creating roles for your workloads | [Developer guide](#developer-guide) |

## Repository layout

| Path | What it is | How it's applied |
|---|---|---|
| [`accounts/`](accounts/) | The main Terraform configuration: account assignments, plus delegations, platform roles, GitHub OIDC provider and guardrails, fanned out to every account a delegation's permission set is assigned to. | GitHub Actions on merge (or locally) |
| [`bootstrap/state-bucket/`](bootstrap/state-bucket/main.tf) | S3 bucket for the `accounts/` Terraform state. | Once, by hand (local state) |
| [`bootstrap/github/`](bootstrap/github/setup.sh) | Script that sets up the GitHub repository and the AWS roles the workflow uses. Reusable for other organizations. | Once, by hand; re-run to repair or sync |
| [`.github/`](.github/workflows/terraform.yml) | The plan/apply workflow and its helpers. | — |
| [`examples/`](examples/) | Policy templates for developers, and an example `AdministratorAccess` delegation. Not used by Terraform. | — |

All commands below run from the repository root unless they `cd` somewhere.

---

## One-time setup

Do these steps once per organization, in order.

### Prerequisites

- An AWS Organization with IAM Identity Center, the permission sets your
  delegations and assignments name (for example `PowerUserAccess`), and the
  groups and users they name (for example synced from your IdP). Terraform
  doesn't create permission sets, groups or users.
- `OrganizationAccountAccessRole` (or another role, set as `execution_role_name`)
  in every account a delegation's permission set is assigned to, assumable from
  the management account.
  Organizations creates it only in accounts it created; add it by hand to
  invited accounts.
- Management-account AWS credentials.
- A GitHub organization, and a `gh` login that can create repositories and
  teams there (an org owner, or a member if the org allows members to).
- Terraform ≥ 1.10, `bash`, AWS CLI v2, `jq`, `git` and the GitHub CLI `gh`.

### 1. Create the state bucket

```bash
cd bootstrap/state-bucket
cp terraform.tfvars.example terraform.tfvars    # bucket_name, org_id
terraform init && terraform apply
cd ../..
```

Use credentials for the account that should hold the state. The bucket only
accepts IAM roles inside the organization. This configuration keeps its own
state in a local, git-ignored `terraform.tfstate`; keep that file somewhere safe.

### 2. Enable resource control policies

In the management account:

```bash
aws organizations enable-policy-type \
  --root-id "$(aws organizations list-roots --query 'Roots[0].Id' --output text)" \
  --policy-type RESOURCE_CONTROL_POLICY
```

### 3. Configure `accounts/`

```bash
cd accounts
cp backend.hcl.example backend.hcl                # state bucket + region
cp terraform.tfvars.example terraform.tfvars      # account_assignments, delegations, github_orgs, ...
cd ..
```

`account_assignments`, `delegations` and `github_orgs` are required; see
[Inputs](#inputs-accountsvariablestf) for the rest. Both files are git-ignored,
so the repository can be public.

CI splits `terraform.tfvars` in two. The `account_assignments` and
`delegations` blocks become the `TF_ACCOUNT_ASSIGNMENTS` and `TF_DELEGATIONS`
repository variables, which you can read and edit in GitHub (see
[Changing access](#changing-access)). The rest becomes the `TFVARS_BASE64`
secret. The `access` and `secrets` steps of the setup script do the split.
If permission sets are already assigned by hand,
[import them](#importing-existing-assignments) before the first apply.

Before the first apply, list in `trusted_external_account_ids` every AWS
account **outside** the organization that assumes roles in your accounts (for
example monitoring or security vendors). The
[`sts-assumerole-org-only`](#guardrails) guardrail blocks all others.

### 4. Set up the GitHub repository and CI access

[`bootstrap/github/setup.sh`](bootstrap/github/setup.sh) holds every `gh` and
AWS CLI command needed. It is idempotent. Put its settings in
`bootstrap/github/settings.env` (git-ignored, `KEY=value` lines), or pass them
as environment variables; see
[GitHub repository and workflow](#github-repository-and-workflow) for the list
and defaults:

```bash
cat > bootstrap/github/settings.env <<'SETTINGS'
GH_ORG=<github-org>
GH_REPO=aws-access-management
GH_APPROVER=<github-user>,<github-user>
SETTINGS
gh auth login -h github.com -s admin:org,workflow
bootstrap/github/setup.sh
```

The script also stores the settings as Actions variables on the repository, so
later runs without the file need only `GH_ORG` and `GH_REPO`.

It creates the repository, teams, Actions settings, `CODEOWNERS`, the AWS
OIDC provider and plan/apply roles, the `production` environment, the secrets
and the branch rulesets, and makes the first push to `main`. See
[GitHub repository and workflow](#github-repository-and-workflow) for what each
piece does.

If you're not an org owner, the script warns where an owner has to step in.
For example, adding members to the team after you've stopped being its
maintainer.

### 5. First apply

The first push to `main` starts the workflow. Review the plan summary of the
`plan-main` job, then approve the `production` environment to apply. (Or apply
locally: see [Running Terraform locally](#running-terraform-locally).)

Then:

1. **Assign the permission sets** to the accounts in Identity Center, if they
   aren't already. Assign them only after the apply: provisioning fails in an
   account where the delegation policy doesn't exist yet.
2. **Test the GitHub guardrail.** A workflow in a repository outside
   `github_orgs` must get `AccessDenied` from `AssumeRoleWithWebIdentity` in a
   member account. If it doesn't, the RCP isn't matching. Fix that before
   relying on it.

---

## Day-to-day operations

### Making a change

Every change goes through a pull request to `main`:

1. Create a branch **in this repository**, not a fork. Fork PRs get no AWS
   credentials, so their `plan` check fails.
2. Open a pull request. The `plan` job runs `terraform fmt -check`, `validate`
   and `plan`. It must pass.
3. An approver reviews and approves the pull request, then it is merged.
4. On `main`, the `plan-main` job plans again. If anything changes, the
   `apply` job waits for an approver to approve the `production` environment.
5. After approval, `apply` plans once more and stops if the list of changed
   resources differs from what was approved, then applies.

| Who | Can |
|---|---|
| Org members (team `aws-access-management`) | Push branches and open pull requests. |
| Org owners | Everything a repository admin can, including changing rulesets and the environment. |
| Approvers (`GH_APPROVER`) | Approve pull requests (as code owners; one approval is enough); approve applies; merge their own pull requests without an approval, but only through a pull request. |
| Anyone | Push to `main` directly: nobody can. Skip the `plan` check: nobody can. |

**The plan is not shown in the logs.** The repository is public, and so are its
Actions logs. The jobs show only which resources change and how (for example
`create terraform_data.platform_roles["platform-eks-node"]`). Account,
organization, OU and Identity Center IDs, and group and user names, are masked. To review the full diff,
check out the branch and run `terraform plan` locally.

The apply's safety check compares the list of resources and actions, not their
contents. If `main` moves between approval and apply, re-run the workflow and
review again.

### Changing a delegation's policies

Edit a template under `accounts/policies/delegations/<key>/` and open a pull
request, or change that delegation's entry in the `TF_DELEGATIONS` variable (see
[Changing access](#changing-access)). When applied,
only that delegation's `terraform_data.delegated_iam_policies["<key>"]` is
replaced:

1. `destroy-policies.sh` runs first. It leaves every policy that is still
   attached (the delegation policy on Identity Center roles, the boundary on
   roles that use it). In an account where a policy isn't attached to anything,
   it is deleted and recreated seconds later with the same ARN.
2. `apply-policies.sh` adds a new default version of each policy in every
   account. When a policy already has five versions, the oldest non-default one
   is deleted first.

Permission sets reference the delegation policy by name, so the new version
takes effect without re-provisioning.

### Changing access

In CI, `account_assignments` and `delegations` come from repository variables,
not secrets, so you can read them in GitHub as well as edit them:
**Settings → Secrets and variables → Actions → Variables**. Locally they stay
in `accounts/terraform.tfvars`.

| Variable | Holds | Written to (in CI) |
|---|---|---|
| `TF_ACCOUNT_ASSIGNMENTS` | The whole `account_assignments = { … }` block, in HCL | `accounts/account_assignments.auto.tfvars` |
| `TF_DELEGATIONS` | The whole `delegations = { … }` block, in HCL | `accounts/delegations.auto.tfvars` |

1. Edit the block in `accounts/terraform.tfvars` and run
   `bootstrap/github/setup.sh access`, or edit the variable in GitHub. Each
   variable may set only its own block; the run fails if it sets anything else,
   or if the `TFVARS_BASE64` secret also sets that block.
2. Editing a variable doesn't start a run. Run the workflow on `main` by hand
   (**Actions → terraform (accounts) → Run workflow**), check the plan, then
   approve the apply. Each run prints the delegations in its log and job
   summary. The assignments' account IDs, OU IDs and group and user names
   are masked there, because the masks come from AWS. A name that isn't in
   Identity Center can't be masked: create the group in Google (email
   `awsaccess-…`) and wait for the sync to bring it into Identity Center
   before you add it here. Otherwise that name shows in the log and
   the plan fails with "GROUP not found".

An edit has no review and no history, and it takes effect on the next run.
Copy the old value before you change it. Variables are not secrets: anyone who
can run a modified workflow in the repository can print them.

Keep your local file and the variables the same. `setup.sh access` sets each
variable from its block in the file. If a variable differs, for example after
an edit in GitHub, it shows the difference and asks whether to replace the
GitHub value. If you answer no, it keeps the GitHub value and warns at the end;
copy that value into your file. Without a terminal it keeps the GitHub value
unless `OVERWRITE_ACCESS=1` is set:

```bash
GH_ORG=<github-org> GH_REPO=<repo> bootstrap/github/setup.sh access
```

### Changing `terraform.tfvars`

The workflow reads `accounts/terraform.tfvars` (everything except
`account_assignments` and `delegations`, which the `secrets` step leaves out)
from the `TFVARS_BASE64` secret, not from the repository. After changing the file locally, update the secret
and then open a pull request (any change under `accounts/` will do, or run the
workflow on `main` by hand):

```bash
GH_ORG=<github-org> GH_REPO=<repo> bootstrap/github/setup.sh secrets
```

### Adding or removing a delegation

- **Add:** create `accounts/policies/delegations/<key>/` with
  `delegation.json.tftpl` and `role-boundary.json.tftpl` (and optionally
  `permission-set-boundary.json.tftpl`) and open a pull request. After it
  merges, add the entry to `TF_DELEGATIONS` and run the workflow (see
  [Changing access](#changing-access)). See [Delegations](#delegations) for the
  templates and rules.
- **Remove:** remove the entry from `TF_DELEGATIONS` and run the workflow. The apply deletes its policies in every
  account, except those still attached (see [Teardown](#teardown)).

### Assigning permission sets

Add, change or remove an entry in the `TF_ACCOUNT_ASSIGNMENTS` variable and run
the workflow (see [Changing access](#changing-access)). Don't assign permission sets in
the Identity Center console: Terraform doesn't see those assignments, and
creating one that exists fails (see
[Importing existing assignments](#importing-existing-assignments)).

```hcl
account_assignments = {
  prod-poweruser = {
    permission_set = "PowerUserAccess"
    groups         = ["AWS Access Prod PU"]   # display name, exactly as in Identity Center
    ous            = ["ou-abcd-22222222"]     # every ACTIVE account beneath it
  }
  dalgo-nonprod-admin = {
    permission_set = "AdministratorAccess"
    groups         = ["AWS Access NonProd Dalgo Administrator"]
    users          = ["jane@example.org"]     # user name
    accounts       = ["111122223333"]
  }
}
```

- Identity Center assigns per account, so an OU expands to its `ACTIVE`
  accounts, including nested OUs.
- **Assigning a delegation's permission set** (one listed in a delegation's
  `permission_sets`) also covers that OU or account with everything the
  delegation needs: its policies, the platform roles, the GitHub OIDC provider
  and the [guardrails](#guardrails). Terraform creates those before the
  assignment, because a permission set that references a missing delegation
  policy fails to provision. The account needs the execution role.
- Other permission sets (for example `ReadOnlyAccess`) are only assigned.
- A delegation's permission set can't be assigned to the management account, or
  to the root, which contains it. The plan fails if it is.
- Removing an entry deletes its assignments. If that was an account's last
  delegation assignment, the account also drops out of the fan-out (its
  delegation policies are deleted; platform roles and the OIDC provider stay)
  and its guardrail attachments are removed.
- Groups and users must exist in Identity Center. Terraform looks them up by
  name, and the plan fails if one is missing.

### Adding an account

1. Create or move the account into an assigned OU, or add it to an entry's
   `accounts`. If it will get a delegation's permission set, make sure it has
   the execution role.
2. If you changed `TF_ACCOUNT_ASSIGNMENTS`, or in any case for a new account
   under an OU, run the workflow on `main` (**Actions → terraform (accounts) → Run
   workflow**), then approve the apply: a new account under an OU changes no
   file, so nothing else picks it up.

The apply re-runs every fan-out script in every account, because the account
list is a trigger. This is safe; the scripts are idempotent.

### Importing existing assignments

Terraform won't adopt an assignment made by hand: creating it fails with
"already exists". Import each one, locally, before the apply that would create
it. Its address is in the plan (or the `account_assignments` output) and its ID
is `<principal id>,<GROUP|USER>,<account id>,AWS_ACCOUNT,<permission set ARN>,<instance ARN>`:

```bash
cd accounts
terraform import \
  'aws_ssoadmin_account_assignment.this["PowerUserAccess/GROUP:Developers/111122223333"]' \
  "<group id>,GROUP,111122223333,AWS_ACCOUNT,<permission set ARN>,<instance ARN>"
```

Group IDs: `aws identitystore list-groups --identity-store-id <id>`. Permission
set and instance ARNs: `terraform output permission_set_arns`,
`aws sso-admin list-instances`.

### Adding new org members to the team

```bash
GH_ORG=<github-org> GH_REPO=<repo> bootstrap/github/setup.sh teams
```

This needs a `gh` user who is an org owner or the team's maintainer. Org owners
don't need the team; they already have admin access.

### Changing a fan-out script

The scripts in `accounts/scripts/` are not triggers: editing one changes nothing
until its resource is replaced. Replace it locally (`-replace` isn't available
in CI), or make the change in the same pull request as an edit that changes a
trigger:

| Script | Re-run with |
|---|---|
| `apply-policies.sh` | `terraform apply -replace='terraform_data.delegated_iam_policies["<key>"]'` |
| `apply-platform-roles.sh` | `terraform apply -replace='terraform_data.platform_roles["<role>"]'` |
| `apply-github-oidc.sh` | `terraform apply -replace=terraform_data.github_oidc` |
| `lib.sh` | Each resource whose script needs the change. |

`destroy-policies.sh` needs no re-run: Terraform runs the copy on disk the next
time its resource is replaced or destroyed.

### Repairing drift

The objects the fan-out scripts create aren't in Terraform state, so Terraform
can't see if someone changes or deletes them. To repair them, replace the
resource as in the table above.

### Re-provisioning a permission set

Terraform provisions permission sets after attaching policies. If a change
doesn't reach an account (for example, provisioning failed because the policy
didn't exist there yet), provision once:

```bash
aws sso-admin provision-permission-set \
  --instance-arn <arn> --permission-set-arn <arn> \
  --target-type ALL_PROVISIONED_ACCOUNTS
```

### Running Terraform locally

Use an IAM **role** session in the management account, such as an Identity
Center admin login. The state bucket rejects IAM users.

```bash
cd accounts
terraform init -backend-config=backend.hcl
terraform plan
terraform apply
```

### Teardown

Run locally: `terraform destroy`. It deletes the account assignments, detaches the delegation policies and any
permission-set boundaries from the permission sets, deletes the RCPs, then
deletes each delegation's policies in every account, delegation policy first.
A policy still attached somewhere is left in place with a warning: remove the
reference, re-provision the permission set, then run again. A role boundary can
only be deleted once no roles use it. Platform roles and the GitHub OIDC
provider are never deleted automatically.

---

## Components and configuration

### `accounts/`: what it creates

| Resource | What it does |
|---|---|
| `terraform_data.delegated_iam_policies["<delegation>"]` | Runs `scripts/apply-policies.sh`: upserts the delegation's policies (role boundary, optional permission-set boundary, delegation policy) in every account. |
| `aws_ssoadmin_customer_managed_policy_attachment.delegation["<delegation>/<permission set>"]` | Attaches the delegation policy to each of its permission sets, by name. |
| `aws_ssoadmin_permissions_boundary_attachment.delegation["<delegation>/<permission set>"]` | Only for delegations with `permission-set-boundary.json.tftpl`: sets it as the permission sets' boundary. |
| `terraform_data.platform_roles["<role>"]` | Runs `scripts/apply-platform-roles.sh`: upserts the platform role in every account. |
| `terraform_data.github_oidc` | Runs `scripts/apply-github-oidc.sh`: creates the GitHub Actions OIDC provider in every account. |
| `aws_organizations_policy.github_oidc` + attachments | RCP `github-oidc-trusted-orgs` (see [Guardrails](#guardrails)). |
| `aws_organizations_policy.sts_org_only` + attachments | RCP `sts-assumerole-org-only` (see [Guardrails](#guardrails)). |
| `aws_organizations_policy.github_environment` + attachments | RCP `github-environment-roles`, only if a delegation sets `github_environments` (see [Guardrails](#guardrails)). |
| `aws_ssoadmin_account_assignment.this["<permission set>/<GROUP\|USER>:<name>/<account>"]` | One Identity Center assignment per permission set, principal and account (see [Assigning permission sets](#assigning-permission-sets)). |

"Every account" above means every account a delegation's permission set is
assigned to.

Outputs: `target_account_ids`, `target_account_count`, `permission_set_arns`,
`delegation_policies`, `account_assignments`.

### Inputs (`accounts/variables.tf`)

| Input | Default | Purpose |
|---|---|---|
| `account_assignments` | required | See [Assigning permission sets](#assigning-permission-sets). |
| `delegations` | required | See [Delegations](#delegations). |
| `github_orgs` | required | GitHub organizations allowed to use the GitHub OIDC provider, as `<org>` or `<org>@<org-id>`. Case-sensitive. With the ID (`gh api orgs/<org> --jq .id`), repositories with immutable OIDC subjects are allowed too. |
| `execution_role_name` | `OrganizationAccountAccessRole` | Role the fan-out scripts assume in each account. |
| `platform_roles` | the two EKS roles | See [Platform roles](#platform-roles). |
| `trusted_external_account_ids` | none | Accounts outside the org that may still assume roles here. |
| `region` | `us-east-1` | Identity Center region; region for STS and CLI calls. |
| `org_role_arn`, `idcaccount_role_arn` | none | Roles to assume for Organizations and Identity Center calls when Terraform doesn't run in the management account. |

### How the fan-out works

Terraform can't create one native resource per account discovered at plan time:
a provider block can't use `for_each`, and an `aws_iam_policy` needs a provider
pinned to one account. So `terraform_data` resources run scripts that assume
`execution_role_name` in each account and create the objects with the AWS CLI.
(The alternative, a CloudFormation StackSet, would add a second toolchain.)

- `terraform_data` creates nothing in AWS. It stores its triggers in state and
  runs its script when created or replaced.
- Triggers are the account list, the execution role, and a hash of the
  *rendered* policies or platform role. A new account, a template change or a
  tfvars change re-runs the script; editing the script itself does not.
- Templates are rendered by Terraform; the only per-account value is the
  account ID, which the scripts substitute for the token `__ACCOUNT_ID__`.
- If any account fails, the script still processes the others, then exits
  non-zero and the apply fails. Fix the cause and apply again.
- Scripts need `aws` and `jq` (preinstalled on GitHub's `ubuntu-latest` runners).
- Every script is idempotent and safe to re-run. None deletes anything except
  `destroy-policies.sh` (see [Teardown](#teardown)).

| Script | Input (environment) | In each account |
|---|---|---|
| `lib.sh` (sourced) | `ACCOUNT_IDS` (comma-separated), `ROLE_NAME` (execution role), `TARGET_REGION` | Assumes `ROLE_NAME` and runs the script's step with that account's credentials and `ACCOUNT_ID`. The caller must be able to assume `ROLE_NAME` in every account. |
| `apply-policies.sh` | `MANIFEST`: JSON array of `{name, document}`, in creation order | Creates each policy, or adds a new default version to an existing one. At IAM's 5-version limit, it first deletes the oldest non-default version. |
| `apply-platform-roles.sh` | `ROLE_MANIFEST`: JSON `{name, description, trust_policy, managed_policy_arns}` | Creates the role, or resets its trust policy. Attaches the managed policies and leaves extra ones attached by hand. |
| `apply-github-oidc.sh` | none | Creates the OIDC provider, or adds the `sts.amazonaws.com` audience to an existing one. |
| `destroy-policies.sh` | `POLICY_NAMES`: JSON array, in creation order | Deletes the policies in reverse order. A policy still attached (also as a boundary) is left in place with a warning. Any other error fails the run, so Terraform retries. |

### Delegations

A delegation is one naming prefix plus one role boundary, granted to one or
more permission sets. Its key names its template directory:

```
accounts/policies/delegations/<key>/
  delegation.json.tftpl               required: attached to the permission sets
  role-boundary.json.tftpl            required: boundary on every role users create
  permission-set-boundary.json.tftpl  optional: boundary on the permission sets themselves
```

```hcl
delegations = {
  poweruser = {
    permission_sets        = ["PowerUserAccess"]
    prefix                 = "app"
    role_boundary_name     = "PowerUserRoleBoundary"
    delegation_policy_name = "poweruser-iam-delegation" # default "iam-delegation-<key>"
    pass_to_services       = ["ec2.amazonaws.com", "ecs-tasks.amazonaws.com", "pods.eks.amazonaws.com",
                              "events.amazonaws.com", "scheduler.amazonaws.com"]
    platform_roles         = { platform-eks-cluster = ["eks.amazonaws.com"], platform-eks-node = ["eks.amazonaws.com"] }
  }
  infra = {
    permission_sets     = ["PowerUserAccess"]
    prefix              = "infra"
    role_boundary_name  = "InfraDeployRoleBoundary"
    creates_roles_for   = ["poweruser"]
    github_environments = ["*-apply"]
  }
}
```

- `pass_to_services`: services users may pass their prefixed roles to.
- `platform_roles`: platform roles users may pass, and to which services.
- `permission_set_boundary_name`: default `permission-set-boundary-<key>`; used
  only if that template exists.
- `creates_roles_for`: other delegations whose roles this delegation's roles
  may create, each with that delegation's boundary. The templates get them as
  `created_delegations`.
- `github_environments`: GitHub environment names or patterns. If set, the
  `github-environment-roles` RCP lets only GitHub Actions jobs from
  `github_orgs` that ran in a matching environment assume this delegation's
  roles; every other way of assuming them is denied (see
  [Guardrails](#guardrails)).

To give a permission set more than one prefix and boundary, list it in more
than one delegation. A permission set can have only one permission-set
boundary, so at most one of its delegations may have that template.

The role boundary is never attached to the permission set: it caps the roles
users *create*. Attaching it to the permission set would cancel the IAM
permissions the delegation policy grants.

**Templates** are rendered with Terraform's `templatefile()` and must be valid
JSON at plan time. Variables available to every template:

| Variable | Value |
|---|---|
| `account_id` | The token `__ACCOUNT_ID__`, replaced by the scripts in each account. |
| `prefix`, `role_boundary_name` | This delegation's values. |
| `pass_to_services`, `platform_roles` | This delegation's values. |
| `all_platform_roles`, `all_prefixes` | Across all platform roles / delegations. |
| `managed_policy_names` | Every policy this configuration creates. Protect them all, not just your own. |
| `execution_role_name` | The fan-out role, for templates that protect it. |
| `created_delegations` | `[{prefix, role_boundary_name}]` for each `creates_roles_for` entry. |

A template with loops or optional statements is easiest to write as
`${jsonencode({ ... })}`, like `poweruser/delegation.json.tftpl`. A static one
can be plain JSON with `${account_id}` and `${prefix}`, like
`poweruser/role-boundary.json.tftpl`.

**Allow or Deny.** The `poweruser` delegation is made of Allow statements,
because `PowerUserAccess` has no IAM permissions of its own. A permission set
like `AdministratorAccess` already allows `iam:*`, so Allows add nothing; its
delegation must be made of Denies. See
[`examples/delegations/admin/`](examples/delegations/admin/) and copy it to
`accounts/policies/delegations/admin/` to use it. An admin inside an account
can usually get around Denies in identity policies, so use SCPs for limits
admins must not bypass.

**Validation** rejects configurations where one delegation could reach into
another's resources:

- a prefix that equals or starts another (`app` and `app-data`: `app-*` matches `app-data-*`);
- a managed policy name, platform role name or `execution_role_name` that starts with any `<prefix>-`;
- duplicate policy names across delegations;
- a `platform_roles` entry that isn't in `var.platform_roles`;
- a `creates_roles_for` entry that isn't another delegation, or a
  `github_environments` entry of `*` alone;
- malformed keys or prefixes, or a delegation with no permission sets;
- a rendered policy over the 6,144-character managed policy limit (checked at plan).

### The `poweruser` delegation

| | |
|---|---|
| Permission set | `PowerUserAccess` |
| Users can create | Roles, policies and instance profiles named `app-*`; roles only with `PowerUserRoleBoundary` |
| Users can pass | `app-*` roles to EC2, ECS tasks, EKS Pod Identity, EventBridge and EventBridge Scheduler; the platform EKS roles to EKS |
| Roles they create can use | S3, DynamoDB, SQS, SNS, CloudWatch, CloudWatch Logs, SSM (including Session Manager), ECS, ECR; `secretsmanager:GetSecretValue`, `kms:Decrypt`, `kms:GenerateDataKey`; `events:InvokeApiDestination` and `events:PutEvents` in the same account; passing `app-*` roles to ECS tasks |
| Users can't | Remove a boundary, change the boundary or delegation policies, change roles outside `app-*`, create IAM users or OIDC providers |

### The `infra` delegation

Terraform deploy roles for GitHub Actions. An `app-` role can't build
networks, load balancers or IAM roles, and widening `PowerUserRoleBoundary`
would widen every application's roles. Deploy roles get their own prefix, so
none of the rules for `app-` roles apply to them.

| | |
|---|---|
| Permission set | `PowerUserAccess` (alongside `poweruser`) |
| Users can create | Roles and policies named `infra-*`; roles only with `InfraDeployRoleBoundary` |
| Users can pass | Nothing: `infra-*` roles can't be passed to any service, so they can't end up on an EC2 instance, ECS task or other compute |
| Who can assume them | Only GitHub Actions jobs from `github_orgs` that ran in an environment whose name ends in `-apply` (RCP `github-environment-roles`). No person, role, service or other account. |
| Roles they create can use | EC2 (including VPCs, subnets, gateways and security groups), Elastic Load Balancing, Application Auto Scaling, ECS, ECR, RDS, S3, DynamoDB, SQS, SNS, CloudWatch, CloudWatch Logs, EventBridge, EventBridge Scheduler, SSM, Secrets Manager, ACM; existing KMS keys (no key creation); IAM reads; service-linked roles for ECS, ELB, Application Auto Scaling and RDS |
| …and in IAM | Create and manage `app-*` roles and policies, only with `PowerUserRoleBoundary`, and pass `app-*` roles to ECS tasks and EC2. Nothing else in IAM: no `infra-*` roles, no removing boundaries. |
| Roles they create can't | Share snapshots or images, peer VPCs or attach them to transit gateways or VPNs, change Organizations or accounts |

The account is the only thing that limits *whose* resources a deploy role can
change. Use it only in accounts that belong to one project: in a shared
account, a deploy role can change every project's networks.

### Platform roles

Some services can't run on a role under a role boundary. EKS cluster and node
roles, for example, need EC2 networking, ELB and EKS API access that the
`poweruser` boundary withholds. Each role in `var.platform_roles` is created in
every account **without** a boundary. The default:

| Role | Trusted by | AWS managed policies |
|---|---|---|
| `platform-eks-cluster` | `eks.amazonaws.com` | `AmazonEKSClusterPolicy` |
| `platform-eks-node` | `ec2.amazonaws.com` | `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryReadOnly` |

Trust policies are in `accounts/policies/platform-roles/`. Validation keeps
platform role names outside every prefix, so users can't change them.
Re-running the script resets the trust policy and attaches any new managed
policies; it never detaches or deletes. After a rename, removal or
`terraform destroy`, delete old roles by hand once nothing uses them.

### GitHub OIDC provider

`terraform_data.github_oidc` creates the IAM OIDC provider for
`https://token.actions.githubusercontent.com` (audience `sts.amazonaws.com`) in
every account. An existing provider is kept, and the audience added if
missing. Users can't create OIDC providers; they create their own CI roles,
under the boundary, that trust this one. It is never deleted automatically.

### Guardrails

Resource control policies (RCPs), attached to each OU and account a
delegation's permission set is assigned to. RCPs never apply to the
management account. Each target can have at most five RCPs, including
`RCPFullAWSAccess`; this configuration uses up to three.

- **`github-oidc-trusted-orgs`.** Users write their CI roles' trust policies,
  and IAM can't check what a trust policy says. This RCP denies
  `sts:AssumeRoleWithWebIdentity` with a GitHub token unless its `sub` matches
  `repo:<org>/*`, or `repo:<org>@<org-id>/*` for an entry written as
  `<org>@<org-id>`, for an org in `github_orgs`, so even a role that trusts every
  repository only works from those orgs. Other web-identity federation is not
  affected. See [Known limitations](#known-limitations).
- **`sts-assumerole-org-only`.** Users also control their roles' trust towards
  other AWS accounts. This RCP denies `sts:AssumeRole` (and `TagSession`,
  `SetSourceIdentity`) unless the caller is in the organization, is an AWS
  service, or is in `trusted_external_account_ids`. Web-identity and SAML
  federation are not affected.
- **`github-environment-roles`**, only if a delegation sets
  `github_environments` (the `infra` delegation does). Users write the trust
  policies of these roles too, so a careless one could let a person, an
  application or a pull request run use a deploy role. This RCP denies
  `sts:AssumeRole` and `sts:AssumeRoleWithSAML` on the delegation's roles
  outright, and `sts:AssumeRoleWithWebIdentity` unless the GitHub token's `sub`
  is `repo:<org>/*:environment:<pattern>` (or the immutable
  `repo:<org>@<org-id>/…` form) for an org in `github_orgs` and a pattern in
  `github_environments`. A pull request's token says `:pull_request`, never
  `:environment:`, so it never matches.

### `bootstrap/state-bucket/`

An S3 bucket for the `accounts/` state, with versioning, public access blocked,
TLS required, and access only for IAM roles inside the organization. State is
at `permissions/terraform.tfstate`, with native S3 locking (no DynamoDB table).

### GitHub repository and workflow

**Setup script.** `bootstrap/github/setup.sh [step ...]` runs all steps, or the
ones named. Each is idempotent:

| Step | Does |
|---|---|
| `preflight` | Checks tools, the `gh` login and scopes, and that the AWS credentials are for the management account. |
| `repo` | Creates the repository; squash merges only; deletes branches on merge. |
| `teams` | `GH_TEAM`: every org member except owners (they already have admin access), with Write. Only new members are added: re-adding one would reset their team role. `GH_APPROVER_TEAM`: only the approvers, with Write; anyone else is removed, because this team may bypass review. |
| `actions` | Read-only `GITHUB_TOKEN` that can't approve pull requests; fork workflows wait for approval. |
| `code` | Writes `.github/CODEOWNERS` (the approvers); first push to an empty repository. |
| `aws` | GitHub OIDC provider and the plan/apply roles in the management account. |
| `environment` | `production`: an approver must approve; `main` only; admins can't bypass. |
| `variables` | Stores the settings below as repository Actions variables. |
| `secrets` | `AWS_PLAN_ROLE_ARN`, `TF_STATE_BUCKET`, `TFVARS_BASE64` (repository); `AWS_APPLY_ROLE_ARN` (environment); variable `AWS_REGION`. |
| `access` | Sets `TF_ACCOUNT_ASSIGNMENTS` and `TF_DELEGATIONS` from the `account_assignments` and `delegations` blocks of `terraform.tfvars`. If a variable differs (edited in GitHub), it shows the difference and asks before replacing it. |
| `rulesets` | On `main`: pull request and passing `plan` check for everyone, no bypass; code-owner review, which `GH_APPROVER_TEAM` may bypass only when merging a pull request. |

**Settings** are read, in order of priority, from environment variables,
`bootstrap/github/settings.env` (git-ignored; another file via `SETTINGS_FILE`),
and the repository's Actions variables, where the `variables` step stores them:

| Variable | Default | Purpose |
|---|---|---|
| `GH_ORG`, `GH_REPO` | required | Organization and repository. |
| `GH_APPROVER` | required on first run | Comma-separated users (at most 6) who approve pull requests and applies. One approval is enough. |
| `GH_VISIBILITY` | `public` | `private` needs a paid GitHub plan for the approval gates. |
| `GH_TEAM` | `<repo>` | Team of org members with Write. |
| `GH_APPROVER_TEAM` | `<repo>-approvers` | Team of only the approvers; may bypass review when merging a PR. |
| `APPLY_ENVIRONMENT` | `production` | Environment the apply job runs in. |
| `AWS_REGION` | `us-east-1` | Also used by the workflow. |
| `STATE_KEY` | `permissions/terraform.tfstate` | Must match `accounts/versions.tf`. |
| `EXECUTION_ROLE_NAME` | `OrganizationAccountAccessRole` | Role the fan-out assumes. |
| `ROLE_NAME_PREFIX` | `github-<repo>` | Names of the plan and apply IAM roles. |
| `STATE_BUCKET` | `bootstrap/state-bucket` output | Not stored as a variable (it's a secret). |
| `TFVARS_FILE` | `accounts/terraform.tfvars` | Source of the `TFVARS_BASE64` secret and the `TF_*` access variables. Not stored. |
| `OVERWRITE_ACCESS` | unset | `1` makes the `access` step replace a differing variable without asking. Not stored. |
| `COMMIT_MESSAGE` | `Initial import` | Message of the first commit (`code` step). Not stored. |

The tfvars secret is base64-encoded so it is one line. GitHub masks a
multi-line secret line by line, which would also mask unrelated log text such
as a lone `}`.

**AWS roles for the workflow** (management account):

- `<prefix>-plan`: read-only Organizations and Identity Center access, state
  read and lock, and Identity Store reads (group and user lookups). Trusted by
  pull requests and `main` of this repository.
- `<prefix>-apply`: plan's access, plus state write, RCP management,
  permission-set attachments, account assignments, and assuming `execution_role_name` in accounts
  of this organization only. Trusted only by jobs in the `production`
  environment.

The trust policies use the repository's exact OIDC subject prefix, read from
GitHub. Newer repositories use immutable subjects
(`repo:<org>@<org-id>/<repo>@<repo-id>`), which a renamed or re-created
repository can't match.

**Workflow files:**

| File | Purpose |
|---|---|
| `.github/workflows/terraform.yml` | Jobs `plan` (pull requests), `plan-main` and `apply` (`main`). |
| `.github/actions/aws-login/` | Assumes the AWS role, then masks every account, OU, root and organization ID, and every Identity Center group and user name, read from AWS. It runs before `terraform-setup`, because GitHub logs a step's inputs in clear text and a mask hides only later output. |
| `.github/actions/terraform-setup/` | Terraform, `terraform.tfvars` from the secret, the `*.auto.tfvars` files from the `TF_*` variables, the delegations in the log, `terraform init`. |
| `.github/scripts/plan-summary.sh` | Plans without printing the plan; reports only resource addresses and actions. Its job output is a SHA-256 digest of that list, empty when nothing changes; `apply` compares digests. A digest, because GitHub drops job outputs that contain masked values. |
| `.github/CODEOWNERS` | Makes the approvers the required reviewers. |

### Files in `accounts/`

| File | Purpose |
|---|---|
| `versions.tf` | Terraform ≥ 1.10, AWS provider ≥ 6.0, partial S3 backend. |
| `providers.tf` | Default provider and the optional `aws.org` / `aws.idcaccount` aliases. |
| `variables.tf` | Inputs and their validations. |
| `delegations.tf` | Renders the templates and platform roles into the scripts' manifests. |
| `main.tf` | Discovery, fan-outs, permission-set attachments, RCPs, migration blocks. |
| `outputs.tf` | Outputs. |
| `policies/delegations/<key>/` | Delegation templates. |
| `policies/platform-roles/` | Platform role trust policies. |
| `scripts/lib.sh` | Shared account loop: assume the execution role, run a step, collect failures. |
| `scripts/apply-policies.sh`, `destroy-policies.sh` | Upsert / best-effort delete of one delegation's policies. |
| `scripts/apply-platform-roles.sh` | Upsert one platform role. |
| `scripts/apply-github-oidc.sh` | Create the GitHub OIDC provider. |
| `backend.hcl.example`, `terraform.tfvars.example` | Copy, fill in, keep out of git. |
| `.terraform.lock.hcl` | Provider lock file. Commit it. |

### Known limitations

- **Customized OIDC subjects.** The `github-oidc-trusted-orgs` RCP matches
  `repo:<org>/…` and, for entries written as `<org>@<org-id>`, the immutable
  `repo:<org>@<org-id>/…`. A GitHub org that customizes its `sub` claim format
  in any other way is denied in member accounts.
- **The plan isn't visible in CI.** Review the full diff locally.
- **AWS can't see GitHub's environment settings.** The
  `github-environment-roles` RCP checks the environment's *name*. Whether that
  environment requires a reviewer and allows only `main` is up to each
  repository's admins; see the developer guide.
- **Org owners** can change the repository's rulesets and environment; GitHub
  offers no way to prevent that.
- **Team members can use the plan role** by editing the workflow in a pull
  request. It is read-only, but can read the Terraform state, Organizations and
  Identity Center configuration, and the tfvars secret.

### Moving `account_assignments` and `delegations` out of the secret

Earlier versions sent them to CI inside the `TFVARS_BASE64` secret. Keep them
in `terraform.tfvars`, run the `access` and `secrets` steps of the setup
script, then run the workflow. It stops while the secret still sets either
block.

### Migrating from `ou_id`

Earlier versions covered one OU (`ou_id`) and left account assignments to you.
Replace `ou_id` with `account_assignments` entries for every assignment you
have today, [import them](#importing-existing-assignments), re-run the `aws`
step of `bootstrap/github/setup.sh` (the CI roles need Identity Store reads and
assignment permissions) and update the secret.

The first apply replaces the RCP attachments on the OU with attachments on the
new targets, and re-runs the fan-out scripts if the set of covered accounts
changed. An account under the old OU that has no delegation permission set
assigned drops out of the fan-out.

### Migrating from the single-permission-set layout

Earlier versions took `permission_set_name`, `prefix`, `boundary_policy_name`,
`delegation_policy_name`, `eks_cluster_role_name` and `eks_node_role_name`.
Replace them with a `poweruser` entry in `delegations` that uses the same names
(as in `terraform.tfvars.example`), and run the `access` step of the setup script.

`moved` blocks in `main.tf` map the old resources to the `poweruser` delegation
and the `PowerUserAccess` permission set; edit the second one if your
permission set had another name. The old `terraform_data.eks_roles` is dropped
from state without deleting anything, and `terraform_data.platform_roles` takes
over the existing roles.

The trigger format changed, so the first apply replaces the `poweruser` policy
resource once, with the teardown described in
[Changing a delegation's policies](#changing-a-delegations-policies). To avoid
it, run `terraform state rm terraform_data.delegated_iam_policies` before that
apply; the new resource is then only created.

---

## Developer guide

This section is for users of the `PowerUserAccess` permission set (the
`poweruser` and `infra` delegations). Copy it to your internal docs as needed.

The names below are this deployment's values: prefix `app-`, boundary
`PowerUserRoleBoundary`, EKS roles `platform-eks-cluster` and
`platform-eks-node`. Example files are in [`examples/`](examples/); the
commands assume you run them from the repository root.

### Rules for all roles

1. The role name must start with `app-`.
2. Attach the permissions boundary `arn:aws:iam::<account-id>:policy/PowerUserRoleBoundary` when you create the role.
3. Policies and instance profiles that you create must also start with `app-`.

If you do not obey rules 1 and 2, AWS denies `CreateRole`. You cannot remove the
boundary from a role later. Console options that "create a new role" for you
fail, because their role names don't start with `app-`: create the role first,
then select it.

Your roles can only use these services: S3, DynamoDB, SQS, SNS, CloudWatch,
CloudWatch Logs, SSM (including Session Manager), ECS and ECR. They also have
`secretsmanager:GetSecretValue`, `kms:Decrypt` and `kms:GenerateDataKey`,
read-only access to VPC networking (`ec2:Describe*` for VPCs, subnets, route
tables, network ACLs, security groups and their rules, internet gateways,
availability zones, prefix lists, network interfaces and VPC endpoints), EC2
instances (`ec2:Describe*` for instances and their attributes, instance types,
instance profile associations, volumes, images, key pairs, tags and Elastic IP
addresses), RDS
(`rds:Describe*` for DB instances, subnet groups, parameter groups, engine
versions and snapshots, and `rds:ListTagsForResource`), Application Auto
Scaling targets and policies, and secret resource policies, and
can be EventBridge target roles (`events:InvokeApiDestination` and
`events:PutEvents` in the account). AWS denies all other actions, even if you
attach a policy that allows them. Your roles cannot change IAM: they can only
read roles and instance profiles (`iam:GetRole`, `iam:GetInstanceProfile`) and
pass `app-` roles to ECS tasks. If you need another
service, ask the platform team.

You yourself can pass `app-` roles to EC2, ECS tasks, EKS Pod Identity,
EventBridge rules and EventBridge Scheduler, and the two platform roles to EKS.

### EC2 instance roles

1. Create the role with the trust policy [`ec2-trust-policy.json`](examples/ec2-trust-policy.json).
2. Attach a permissions policy.
3. Create an instance profile with the same name. Add the role to it.
4. Attach the instance profile to the instance.

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BOUNDARY_ARN=arn:aws:iam::${ACCOUNT_ID}:policy/PowerUserRoleBoundary

aws iam create-role --role-name app-my-service-role \
  --assume-role-policy-document file://examples/ec2-trust-policy.json \
  --permissions-boundary "$BOUNDARY_ARN"

aws iam attach-role-policy --role-name app-my-service-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

aws iam create-instance-profile --instance-profile-name app-my-service-role
aws iam add-role-to-instance-profile \
  --instance-profile-name app-my-service-role --role-name app-my-service-role

aws ec2 associate-iam-instance-profile \
  --instance-id i-0123456789abcdef0 \
  --iam-instance-profile Name=app-my-service-role
```

### ECS task roles and execution roles

1. Create two roles for each service:
   - Execution role: `app-<service>-exec`. Example: `app-orders-exec`.
   - Task role: `app-<service>-task`. Example: `app-orders-task`.
2. Use the trust policy [`ecs-tasks-trust-policy.json`](examples/ecs-tasks-trust-policy.json) for the two roles. Replace `<account-id>`. Do not use the EC2 trust policy.
3. Attach the permissions boundary to the two roles.
4. Attach the AWS managed policy `service-role/AmazonECSTaskExecutionRolePolicy` to the execution role.
5. If the task definition gets secrets, give the execution role `secretsmanager:GetSecretValue` or `ssm:GetParameters`. Also give it `kms:Decrypt`. Use a policy that starts with `app-`.
6. Attach a policy to the task role. Give it only the permissions that your application needs.
7. In the task definition, set `executionRoleArn` and `taskRoleArn` to the two new roles.

You cannot rename an IAM role. If your roles do not start with `app-`, create
new roles and update your task definitions.

You can register task definitions with your PowerUserAccess session or from a
CD workflow. For a CD workflow, see [GitHub Actions](#github-actions).

### EKS

1. Do not create an EKS cluster role or node role. AWS denies the console option "create recommended role".
2. Create the cluster. For **Cluster IAM role**, select `platform-eks-cluster`.
3. Create the managed node group. For **Node IAM role**, select `platform-eks-node`.
4. If your pods need AWS access, use EKS Pod Identity:
   1. Install the `eks-pod-identity-agent` add-on on the cluster.
   2. Create a role that starts with `app-`. Attach the permissions boundary.
   3. Use the trust policy [`eks-pod-identity-trust-policy.json`](examples/eks-pod-identity-trust-policy.json).
   4. Run `aws eks create-pod-identity-association` to link the role to your Kubernetes service account.

You can use the two platform roles. You cannot change them.

Do not use IRSA. IRSA needs an IAM OIDC provider, and you cannot create one.

### Scheduled jobs (EventBridge)

To call an HTTP endpoint on a schedule (for example a cron endpoint):

1. Create an EventBridge **connection** (the endpoint's auth) and an **API
   destination** for the endpoint.
2. Create a role `app-<service>-eventbridge` with the permissions boundary and
   this trust policy (replace `<account-id>`):
   ```json
   { "Version": "2012-10-17", "Statement": [{ "Effect": "Allow",
     "Principal": { "Service": "events.amazonaws.com" }, "Action": "sts:AssumeRole",
     "Condition": { "StringEquals": { "aws:SourceAccount": "<account-id>" } } }] }
   ```
   Give it a policy (name starting `app-`) that allows `events:InvokeApiDestination`
   on the API destination's ARN.
3. Create a rule with a schedule (`rate(...)` or `cron(...)`), target the API
   destination, and select the role from step 2 under **Use existing role**.

Don't reuse an EC2 instance role: it trusts only `ec2.amazonaws.com`, so
EventBridge can't assume it. For EventBridge Scheduler targets (ECS tasks, SQS,
SNS), the role trusts `scheduler.amazonaws.com` instead. A schedule group has
no role; the role belongs to each schedule.

### GitHub Actions

Each account has the GitHub OIDC provider. Do not create it. Only workflows in
the GitHub organizations that the platform team approved can use it. AWS denies
workflows from other organizations.

1. Create a role for your workflow. Example: `app-<repo>-ci`. Attach the permissions boundary.
2. Use the trust policy [`github-actions-trust-policy.json`](examples/github-actions-trust-policy.json). Replace `<account-id>`, `<github-org>` and `<repo>`.
3. Set `sub` to one repository and one branch or environment. Do not use a wildcard.
4. Attach a permissions policy to the role. The policy name must start with `app-`.
5. In the workflow file, add this permission:

   ```yaml
   permissions:
     id-token: write
     contents: read
   ```

6. In the workflow, use the `aws-actions/configure-aws-credentials` action. Set `role-to-assume` to the ARN of your role. Set `aws-region` to your region.

**Check your repository's subject format first.** Newer repositories use
immutable subjects, `repo:<org>@<org-id>/<repo>@<repo-id>:…`, instead of
`repo:<org>/<repo>:…`. A repository admin can see which one yours uses:

```bash
gh api repos/<github-org>/<repo>/actions/oidc/customization/sub --jq .sub_claim_prefix
```

Use that prefix in `sub`. The GitHub guardrail allows immutable subjects only
for orgs listed with their ID in `github_orgs`; if your role is denied even
though its trust policy matches, ask the platform team.

To deploy to ECS from the workflow:

1. Use the policy [`ecs-deploy-policy.json`](examples/ecs-deploy-policy.json) as the permissions policy. Name it `app-<repo>-deploy`.
2. Replace `<region>`, `<account-id>`, `<repository>` and `<service>`.
3. In `PassTaskAndExecutionRoles`, list only the task role and execution role of your service. The two roles must start with `app-`.

The workflow can then push images to ECR, register task definitions and update
the ECS service. It can pass `app-` roles only to ECS tasks. AWS denies all
other `iam:PassRole` requests.

### Terraform deploy roles (`infra-`)

Use an `infra-` role when a workflow runs `terraform apply` for your
application's infrastructure: VPCs, subnets, security groups, load balancers,
ECS services, RDS and the application's `app-` roles. Keep `terraform plan` on
an ordinary `app-` role with read-only permissions.

Use deploy roles only in an account that holds your project alone. A deploy
role can change everything in its account, including other projects'
resources in a shared account.

1. **In GitHub**, create an environment for each deploy target (repository
   Settings → Environments). Its name must end in `-apply`, for example
   `staging-apply`. Under **Required reviewers**, list the people who must
   approve each deploy, and turn on **Prevent self-review**. Under
   **Deployment branches**, allow only `main`.
2. **In the workflow**, run `terraform apply` in a job with
   `environment: staging-apply`. GitHub pauses the job until a reviewer
   approves it.
3. **In AWS**, create the role. The name must start with `infra-`, for example
   `infra-<repo>-staging-deploy`. Attach the permissions boundary
   `arn:aws:iam::<account-id>:policy/InfraDeployRoleBoundary`.
4. Use the trust policy
   [`github-actions-deploy-trust-policy.json`](examples/github-actions-deploy-trust-policy.json).
   Replace `<account-id>`, `<github-org>`, `<repo>` and `<environment>`, using
   your repository's subject prefix (see [GitHub Actions](#github-actions)).
5. Attach a permissions policy with what your Terraform needs. The policy name
   must start with `infra-`. IAM Access Analyzer can generate one from a
   CloudTrail trail of a run.

AWS refuses an `infra-` role to anything except a GitHub Actions job that ran
in an environment ending in `-apply`, whatever the trust policy says. You can't
assume it yourself, attach it to an EC2 instance or ECS task, or use it from a
pull request.

Roles that your Terraform creates must start with `app-` and carry
`PowerUserRoleBoundary`, as if you created them yourself. The deploy role can
pass them only to ECS tasks and EC2 instances.
