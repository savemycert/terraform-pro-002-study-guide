# Terraform Pro 002 Sample Questions with Answers

20 worked practice questions for the **HashiCorp Certified: Terraform Infrastructure Engineer Professional (002) (Terraform Pro 002)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [Terraform Pro 002 practice questions](https://www.savemycert.com/practice/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide) on SaveMyCert.

## Question 1

*Scalable Terraform configuration design*

**A platform team's requirement says the environment input of a shared module may only be dev, staging or prod, and a mistyped value must stop the run before Terraform produces any plan. What should the module author add?** Choose one.

- **a.** A check block with an assert that compares the environment variable
- **b.** A string type constraint on the variable with nullable set to false
- **c.** A validation block on the variable using contains() in its condition
- **d.** A precondition on each resource that reads the environment variable

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A check block only reports a warning; the run continues, so the bad value would still be planned.
- **b** ❌ A string type and nullable = false reject null or non-string values, but any string, including a typo, is accepted.
- **c** ✅ Input variable validation runs before a plan is generated and errors when the condition is false, so a typo such as "prdo" stops the run immediately.
- **d** ❌ A precondition is checked during planning, later than input validation, and the rule must be repeated on every resource that reads the input instead of living with the input.

**The concept.** Input variable validation encodes allowed values for an input and is checked before Terraform builds a plan.

**Why this is correct.** The requirement has two parts: only three allowed values, and failure before planning. A validation block on the variable checks the value as soon as Terraform evaluates the input, before planning, and errors with your error_message. A precondition would also error, but it is checked later, while the plan is built, and must be copied onto every resource; a check block only warns; a type constraint cannot list allowed values.

**How to reason it out**

1. Identify where the rule belongs: on the input itself.
2. Note the timing requirement: before a plan exists.
3. Recall that validation errors before planning while check blocks only warn.
4. Reject type constraints, which cannot express an allowed-value list.

> **Exam tip:** Allowed values for an input belong in a validation block on that variable.

</details>

📖 Learn this topic: [Terraform Professional (002): Turning Requirements into Predictable, Secure Configuration](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-professional-predictable-secure-configuration/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 2

*Scalable Terraform configuration design*

**A module that targets Terraform 1.15 declares these inputs:
```hcl
variable "min_size" {
  type = number
}

variable "max_size" {
  type = number
  validation {
    condition     = var.max_size >= var.min_size
    error_message = "max_size must be at least min_size."
  }
}
```
A caller sets min_size = 4 and max_size = 2. What happens when the caller runs terraform plan?** Choose one.

- **a.** Terraform rejects the module because validation may reference var.max_size alone
- **b.** Terraform reports the validation error message and produces no plan
- **c.** Terraform produces the plan and prints the error message as a warning
- **d.** Terraform produces the plan and reports the error message later, during apply

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ That restriction applied before Terraform 1.9. Current versions allow validation rules to refer to other input variables and objects in the module.
- **b** ✅ Since Terraform 1.9, validation conditions can refer to other variables in the same module, so the rule is evaluated and fails before a plan is produced.
- **c** ❌ A failed validation is an error, not a warning; only check blocks downgrade failures to warnings.
- **d** ❌ Validation runs before planning when the values are known, as both literals are here; it does not wait until apply.

**The concept.** Input variable validation rules can reference other variables and objects in the same module (Terraform 1.9 and later).

**Why this is correct.** The values are literals, so they are known before planning. Terraform 1.9 made validation conditions general expressions that may reference other input variables, so var.min_size is allowed and the comparison 2 >= 4 is false. Validation failure is an error that stops the run before a plan. The tempting distractor describes the pre-1.9 rule that a condition could reference only its own variable.

**How to reason it out**

1. Check the Terraform version: 1.15 is well past 1.9.
2. Recall that validation may reference other variables since 1.9.
3. Evaluate the condition with the caller's values: 2 >= 4 is false.
4. Recall that a failed validation is an error raised before planning.

> **Exam tip:** Since Terraform 1.9, a validation block can compare one input with another.

</details>

📖 Learn this topic: [Terraform Professional (002): Turning Requirements into Predictable, Secure Configuration](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-professional-predictable-secure-configuration/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 3

*Scalable Terraform configuration design*

**A teammate adds this configuration, and terraform plan stops with an Invalid for_each argument error.
```hcl
variable "buckets" {
  type    = list(string)
  default = ["logs", "assets", "backups"]
}

resource "aws_s3_bucket" "this" {
  for_each = var.buckets
  bucket   = "acme-${each.key}"
}
```
Which for_each value fixes the error and still creates one bucket per name?** Choose one.

- **a.** for_each = toset(var.buckets)
- **b.** for_each = tomap(var.buckets)
- **c.** for_each = tolist(var.buckets)
- **d.** for_each = var.buckets[*]

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A set of strings is an accepted for_each type, and each.key becomes each bucket name.
- **b** ❌ tomap cannot convert a list of strings into a map, so the expression itself fails.
- **c** ❌ The value is already a list; for_each does not accept lists, so the same error remains.
- **d** ❌ A splat over a list still returns a list (a tuple), which for_each rejects.

**The concept.** for_each accepts only a map or a set of strings; a list or tuple must be converted explicitly.

**Why this is correct.** Terraform does not implicitly convert lists or tuples to sets for for_each, because list order and duplicates have no meaning as instance keys. Wrapping the list in toset() produces a set of strings, so each instance is keyed by the bucket name and each.key resolves to it. tolist and a splat keep the value a list, and tomap cannot build a map from a plain list of strings.

**How to reason it out**

1. Read the error: for_each received a list.
2. Recall the accepted types: a map or a set of strings.
3. Find the option that converts the list into a set.
4. Check that each.key still yields the bucket name.

> **Exam tip:** for_each takes a map or a set of strings, so wrap lists in toset().

</details>

📖 Learn this topic: [Terraform Professional: Tracing Variables, Locals, Outputs and for_each](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-tracing-variables-locals-for-each/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 4

*Scalable Terraform configuration design*

**A platform team builds default tags for every resource in a shared module:
```hcl
locals {
  base = { owner = "platform", env = "dev", cost = "shared" }
  team = { env = "prod", team = "payments" }
  tags = merge(local.team, local.base)
}
```
A reviewer checks the merged tags. What does local.tags["env"] evaluate to?** Choose one.

- **a.** "dev"
- **b.** ["prod", "dev"]
- **c.** An error: duplicate key "env"
- **d.** "prod"

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. merge() lets later arguments override earlier ones; local.base is the last argument, so its env value replaces the team value.
- **b** ❌ merge() does not collect conflicting values into a list; one value per key survives.
- **c** ❌ Duplicate keys across merge() arguments are allowed; the later argument simply wins. Duplicate-key errors come from for expressions, not merge().
- **d** ❌ This would be the result with the arguments reversed, merge(local.base, local.team). As written, local.team comes first and is overridden.

**The concept.** merge() combines maps or objects left to right, and when the same key appears more than once the value from the later argument is kept.

**Why this is correct.** The deciding fact is argument order. local.team supplies env = "prod" first, then local.base supplies env = "dev" and overrides it, so the merged map has env = "dev". The fix is to pass the team map last. merge() never raises an error for repeated keys and never builds a list of the competing values.

**How to reason it out**

1. Read the merge() arguments from left to right.
2. Note every key that appears in more than one argument.
3. Keep the value from the right-most argument for each such key.

> **Exam tip:** In merge(), the right-most argument wins, so put overrides last.

</details>

📖 Learn this topic: [Terraform Professional (002): functions, expressions, dynamic blocks and custom conditions](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-functions-expressions-dynamic-blocks/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 5

*Terraform state and backend operations*

**To give each environment its own state bucket, an engineer edits the root module's backend block:
```hcl
terraform {
  backend "s3" {
    bucket = var.state_bucket
    key    = "app/terraform.tfstate"
    region = "eu-west-1"
  }
}
```
The variable has a default value. What happens when the engineer runs terraform init?** Choose one.

- **a.** Init prompts for the state_bucket value before it configures the backend block
- **b.** Init reads state_bucket from terraform.tfvars when it is present
- **c.** Init stops with an error because the block refers to a named value
- **d.** Init uses the default value declared on state_bucket for this block

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Terraform prompts only for required backend arguments left out of a partial configuration; it does not evaluate variables in the backend block.
- **b** ❌ Variable definition files feed input variables during plan and apply; they are not read into the backend block.
- **c** ✅ A backend block cannot refer to named values such as input variables, locals or data source attributes, so initialization fails with an error.
- **d** ❌ Backend configuration is processed before variables are evaluated, so a variable default is never substituted into it.

**The concept.** A backend block is static: it cannot reference input variables, locals or data source attributes.

**Why this is correct.** Terraform needs the backend before it can evaluate the rest of the configuration, so the backend block accepts only literal values. Referencing var.state_bucket is an error at init. Per-environment values belong in partial configuration supplied with -backend-config, not in variables, defaults or tfvars files.

**How to reason it out**

1. Notice the backend argument is an expression, not a literal.
2. Recall that backend blocks cannot refer to named values.
3. Conclude that init fails rather than substituting a value.
4. Use -backend-config for values that differ by environment.

> **Exam tip:** Backend blocks take literals only; vary them with -backend-config, never with variables.

</details>

📖 Learn this topic: [Terraform Professional: Remote Backends and Remote State](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-remote-backends-remote-state/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 6

*Terraform state and backend operations*

**An engineer joins a team whose production configuration tracks about 300 resources across several modules. Before editing the network module, they want a read-only inventory of the resource instance addresses under module.network, without downloading or opening the state file. Which command should they run?** Choose one.

- **a.** terraform state list module.network
- **b.** terraform state show module.network
- **c.** terraform show -json module.network
- **d.** terraform output -json module.network

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ state list accepts an address prefix as a filter and prints every tracked instance under module.network, reading the state without changing it.
- **b** ❌ state show prints the attributes of exactly one resource instance; a module address matches many instances and is rejected.
- **c** ❌ terraform show takes an optional path to a state or plan file, not a resource address, so module.network is treated as a file path.
- **d** ❌ terraform output reads root module output values by name; it does not list resource instances inside a child module.

**The concept.** terraform state list prints the addresses of resource instances tracked in state and accepts address prefixes as filters.

**Why this is correct.** The requirement is a list of addresses scoped to one module, read-only. terraform state list takes optional addresses that filter its result, so module.network lists every instance inside that module. state show needs a single instance; terraform show takes a file path rather than an address; terraform output only reads root outputs.

**How to reason it out**

1. Note the need: many addresses, not one object's attributes.
2. Recall that state list accepts address filters such as a module path.
3. Reject commands that take a single instance, a file path or an output name.

> **Exam tip:** Many addresses: terraform state list (filter by prefix). One object's attributes: terraform state show.

</details>

📖 Learn this topic: [Terraform Professional: Inspecting State and Remediating Drift](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-state-inspection-drift-remediation/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 7

*Infrastructure lifecycle and operations*

**A team manages dev, staging and prod from one Terraform configuration with an S3 backend. A new security rule says prod applies must run with an AWS role that dev engineers cannot assume, and prod state must sit in a bucket only the platform team can read. Which way of separating the environments meets the rule?** Choose one.

- **a.** CLI workspaces dev, staging and prod in the existing configuration
- **b.** One configuration with a -var-file per environment on the same backend
- **c.** CLI workspaces plus a provider role ARN chosen by terraform.workspace
- **d.** A separate root configuration and backend for each environment

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Workspaces in one working directory share the same backend, so prod state lands in the same bucket that dev engineers already use.
- **b** ❌ Variable files change inputs only; the backend, and whoever can read it, is the same for every environment.
- **c** ❌ This changes the provider role, but all workspaces still share one backend and its access, so prod state stays readable to dev engineers.
- **d** ✅ Each root has its own backend block (prod's own bucket) and runs with its own credentials, so prod state and the prod role can be locked to the platform team.

**The concept.** CLI workspaces give several states to one configuration through one backend; separate root configurations give each environment its own backend and credentials.

**Why this is correct.** The deciding requirement is isolation of state access and credentials. HashiCorp documents that CLI workspaces are not appropriate for deployments needing separate credentials and access controls, because every workspace uses the same backend. Choosing a role per workspace fixes only the provider side, and tfvars files change only inputs. A separate root configuration per environment can point prod at its own bucket and run with prod-only credentials.

**How to reason it out**

1. Identify the constraint: prod state and prod credentials isolated from dev engineers.
2. Recall that every CLI workspace in a directory uses the same backend.
3. Note that per-workspace inputs or role ARNs do not change who can read the backend.
4. Choose a structure that gives prod its own backend and credentials.

> **Exam tip:** Separate credentials or access controls per environment: separate root configurations, not CLI workspaces.

</details>

📖 Learn this topic: [Terraform Professional: Scaling Projects and Multiple Environments](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-scaling-projects-multiple-environments/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 8

*Infrastructure lifecycle and operations*

**A developer wants to stand up a temporary, parallel copy of the team's staging infrastructure to test a feature branch, using the same configuration, backend and credentials, and to tear it down afterwards. Which approach does HashiCorp describe for this?** Choose one.

- **a.** Run the branch's plan and apply with -target on the changed staging resources
- **b.** Pull the staging state into a local file and apply the branch against that copy
- **c.** Create a CLI workspace for the branch; destroy and delete it after testing
- **d.** Copy the staging root module into a new directory with its own backend block

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ -target still operates on staging's own state and objects; it creates no parallel copy and is meant for exceptional use only.
- **b** ❌ The copied state still points at the real staging objects, so the branch apply would change staging instead of creating a copy.
- **c** ✅ Creating a parallel, distinct copy of a set of infrastructure to test changes is the documented use case for CLI workspaces.
- **d** ❌ This works but adds a new backend and a second copy of the code for a short-lived test, which the requirement to reuse the same backend rules out.

**The concept.** A CLI workspace is a separate state for the same configuration and backend, which makes it a cheap way to create a parallel copy of infrastructure.

**Why this is correct.** HashiCorp's stated use case for multiple workspaces is creating a parallel, distinct copy of a set of infrastructure to test changes before touching the main deployment. A new workspace starts with empty state, so apply creates a second set of objects; destroy and workspace delete remove it. Copying state would bind the branch to the real staging objects, and -target still acts on staging itself.

**How to reason it out**

1. Note the need: a temporary copy, same configuration, backend and credentials.
2. Recall that a new workspace has empty state, so apply creates new objects.
3. Clean up with destroy, then delete the workspace.

> **Exam tip:** Short-lived parallel copy of the same infrastructure: a CLI workspace.

</details>

📖 Learn this topic: [Terraform Professional: Scaling Projects and Multiple Environments](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-scaling-projects-multiple-environments/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 9

*Infrastructure lifecycle and operations*

**A platform team's release pipeline has a plan job and a later apply job, separated by a manual approval. Auditors require that the apply job changes exactly what the approver reviewed, even if someone merges another commit in between. Which command pair should the two jobs run?** Choose one.

- **a.** terraform plan -out=release.tfplan, then terraform apply release.tfplan
- **b.** terraform plan -detailed-exitcode, then terraform apply -auto-approve
- **c.** terraform plan -out=release.tfplan, then terraform apply -auto-approve
- **d.** terraform plan -json > release.json, then terraform apply release.json

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The saved plan file records the proposed changes; applying it performs exactly those operations without re-planning.
- **b** ❌ The exit code only reports whether changes exist; the apply still re-plans from whatever configuration is checked out.
- **c** ❌ Without the file argument, apply creates a brand-new plan from the current configuration, so a later commit could be applied unreviewed.
- **d** ❌ The -json flag streams machine-readable log output; it is not a plan file and apply cannot execute it.

**The concept.** terraform apply has two modes: automatic plan mode, which plans again, and saved plan mode, which executes a plan file produced by terraform plan -out.

**Why this is correct.** Only a saved plan ties the apply to the reviewed proposal. Passing the file to terraform apply performs exactly the operations it contains, and Terraform treats passing the file as the approval. Any apply run without the file plans again from the current checkout, which can include changes nobody reviewed. JSON log output and exit codes describe a plan but cannot be applied.

**How to reason it out**

1. Identify the requirement: apply the reviewed changes and nothing else.
2. Recall that apply without a plan file re-plans from current configuration.
3. Choose plan -out in the first job and apply <file> in the second.

> **Exam tip:** Reviewed plan = terraform plan -out=FILE, then terraform apply FILE.

</details>

📖 Learn this topic: [Terraform Professional: Planning and Applying Infrastructure Changes](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-planning-applying-changes/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 10

*Infrastructure lifecycle and operations*

**A team must bring 12 existing security groups under Terraform management. Change control says that every change to state must first appear in a plan that reviewers approve in the pull request, and nothing may be written to state before that approval. Which approach meets this?** Choose one.

- **a.** Run terraform import for each group, then review terraform plan
- **b.** Add import blocks for the groups, review terraform plan, then apply it
- **c.** Add moved blocks that map the groups into state, review the plan, then apply
- **d.** Pull the state, add the groups to it, then push it with terraform state push

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The terraform import command writes each object into state immediately, so state changes before anyone reviews a plan.
- **b** ✅ Import blocks are processed during plan, so reviewers see each import in the proposed plan and state changes only when the approved plan is applied.
- **c** ❌ moved blocks change the address of objects Terraform already manages; they cannot adopt unmanaged objects.
- **d** ❌ Hand-editing and pushing state bypasses the plan entirely and risks corrupting the state file.

**The concept.** Terraform offers two import paths: the import block, which is planned and applied like any other change, and the terraform import command, which writes to state directly.

**Why this is correct.** An import block is processed during terraform plan. The plan lists each object that will be imported, and state is only written when that plan is applied, so the import goes through the same review as any other change. The terraform import command has no plan step: it binds the object to the address in state as soon as it runs. moved blocks only re-address objects that are already managed, and editing state by hand skips review altogether.

**How to reason it out**

1. Note the constraint: state may change only after a reviewed plan.
2. Recall that terraform import writes state immediately, with no plan.
3. Recall that import blocks are planned and applied like other changes.
4. Choose import blocks followed by a reviewed plan and apply.

> **Exam tip:** Need a reviewable import? Use import blocks; terraform import writes state at once.

</details>

📖 Learn this topic: [Terraform Professional: Importing Infrastructure and Managing Its Lifecycle](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-import-infrastructure-lifecycle/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 11

*CI/CD and automation workflows*

**A pull-request job must fail when any .tf file in the repository is not in canonical format, including files under modules/ and envs/. The job must never rewrite files in the checkout. Which command should it run from the repository root?** Choose one.

- **a.** terraform fmt -check -list=true
- **b.** terraform validate -no-color
- **c.** terraform fmt -diff -recursive -list=true
- **d.** terraform fmt -check -recursive

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ -check is right, but without -recursive fmt only processes the current directory, so modules/ and envs/ are never examined.
- **b** ❌ validate checks syntax and internal consistency, not canonical formatting, so misformatted but valid files pass.
- **c** ❌ Without -check, fmt still rewrites every unformatted file it finds; -diff and -list only add output, so the job neither fails nor stays read-only.
- **d** ✅ -check never writes files and exits non-zero when any input is unformatted; -recursive extends it to every subdirectory.

**The concept.** terraform fmt rewrites files to the canonical style; -check turns it into a read-only gate and -recursive widens its scope.

**Why this is correct.** With -check, fmt does not modify files (it implies -write=false) and its exit status is 0 only when the input is already formatted, so the job fails on any finding. By default fmt processes only the specified or current directory, so -recursive is needed for modules/ and envs/. -diff alone shows and still applies changes, and validate does not look at formatting at all.

**How to reason it out**

1. Identify the two requirements: whole repository, no writes.
2. -check gives a read-only pass/fail exit status.
3. -recursive adds subdirectories, which fmt skips by default.
4. Combine them.

> **Exam tip:** CI formatting gate: terraform fmt -check -recursive.

</details>

📖 Learn this topic: [Terraform Professional: CI/CD Pipelines and Deployment Strategies](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-cicd-pipelines-deployment-strategies/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 12

*CI/CD and automation workflows*

**A team's lint job runs terraform fmt -check in the repository root and has passed on every pull request for months. A reviewer now finds that several files in modules/network/ use inconsistent indentation and alignment. The job's log shows no errors. What explains the missed files?** Choose one.

- **a.** fmt skips files in directories that hold a module's own versions.tf
- **b.** fmt -check only reports files changed in the current commit
- **c.** fmt -check reports problems but always exits with status zero
- **d.** fmt only processes the current directory unless -recursive is set

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ fmt has no such rule; module directories are processed like any other once fmt is told to recurse.
- **b** ❌ fmt has no notion of commits; it checks every .tf file in the directories it processes.
- **c** ❌ -check exits non-zero when any input is unformatted; that is what makes it usable as a gate.
- **d** ✅ Without -recursive fmt examines only the given or current directory, so files in modules/network/ were never checked.

**The concept.** terraform fmt's scope: by default only the specified or current directory.

**Why this is correct.** The documentation states that by default fmt only processes the specified or current directory, and -recursive also processes subdirectories. The job therefore checked only the root's .tf files. -check does return a non-zero exit status on findings, and fmt has no commit-aware or module-aware filtering.

**How to reason it out**

1. Note where the job runs and where the bad files live.
2. Recall fmt's default scope is one directory.
3. Recall -check does fail the job on findings it sees.
4. Conclude the files were outside the scope; add -recursive.

> **Exam tip:** No -recursive, no subdirectories: fmt -check from the root misses modules/.

</details>

📖 Learn this topic: [Terraform Professional: CI/CD Pipelines and Deployment Strategies](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-cicd-pipelines-deployment-strategies/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 13

*CI/CD and automation workflows*

**A platform engineer is replacing static AWS access keys in an HCP Terraform workspace. An IAM role that trusts the organization's HCP Terraform OIDC identity provider already exists. Which workspace environment variables let plans and applies authenticate as that role?** Choose one.

- **a.** TFC_AWS_PROVIDER_AUTH=true and TFC_AWS_PLAN_ROLE_ARN=<role ARN>
- **b.** AWS_ROLE_ARN=<role ARN> and AWS_WEB_IDENTITY_TOKEN_FILE=<path>
- **c.** TFC_AWS_PROVIDER_AUTH=true and TFC_AWS_RUN_ROLE_ARN=<role ARN>
- **d.** TFC_AWS_PROVIDER_AUTH=true and AWS_ROLE_ARN=<role ARN>

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The plan role covers plans only. Applies fall back to TFC_AWS_RUN_ROLE_ARN, which is not set, so applies cannot authenticate.
- **b** ❌ HCP Terraform creates and places the identity token itself; without TFC_AWS_PROVIDER_AUTH it never generates one, so there is no token file to point at.
- **c** ✅ These two variables turn on AWS dynamic credentials and name the role HCP Terraform assumes for both run phases.
- **d** ❌ AWS_ROLE_ARN is an AWS SDK variable that HCP Terraform does not read for dynamic credentials; the role must be given in TFC_AWS_RUN_ROLE_ARN.

**The concept.** AWS dynamic provider credentials in HCP Terraform are switched on and pointed at a role with workspace environment variables.

**Why this is correct.** HCP Terraform attempts AWS authentication only when TFC_AWS_PROVIDER_AUTH is present and set to true. TFC_AWS_RUN_ROLE_ARN names the role it assumes with a per-run workload identity token, for both plan and apply unless phase-specific roles are set. A plan-only role leaves applies without a role, and the AWS SDK variables are not read by HCP Terraform, which creates and places the token itself.

**How to reason it out**

1. Identify the provider: AWS dynamic credentials use the TFC_AWS_ prefix.
2. Recall the switch: TFC_AWS_PROVIDER_AUTH must be true or no authentication is attempted.
3. Recall the role variable: TFC_AWS_RUN_ROLE_ARN covers both run phases; TFC_AWS_PLAN_ROLE_ARN covers plans only.

> **Exam tip:** AWS dynamic credentials = TFC_AWS_PROVIDER_AUTH=true + TFC_AWS_RUN_ROLE_ARN, as environment variables.

</details>

📖 Learn this topic: [Terraform Professional (002): Dynamic Provider Credentials and Variable Files](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-dynamic-credentials-variable-files/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 14

*Terraform security and governance*

**A root module that runs in an HCP Terraform workspace declares a third-party API key as an input variable whose default is the real key, and the file is committed to the team's repository. The key must leave the repository while runs keep receiving it. What should the team do?** Choose one.

- **a.** Move the value into a locals block in a separate secrets.tf file
- **b.** Remove the default and store the key as a sensitive workspace variable
- **c.** Move the default into a terraform.tfvars file in the same repository
- **d.** Keep the default and add sensitive = true to the variable declaration

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A local value is still configuration text in the repository, so the key stays committed.
- **b** ✅ The value no longer exists in version control, and HCP Terraform supplies it to every run as a write-only variable that nobody can read back in the UI or API.
- **c** ❌ The key moves to another committed file, so it is still in version control and its history.
- **d** ❌ sensitive only redacts the value in CLI and UI output; the key would still sit in the committed .tf file.

**The concept.** Secret values belong in a secret store or a protected variable, never in configuration text that is committed.

**Why this is correct.** The requirement is that the key leaves the repository. Removing the default and supplying the value as a sensitive workspace variable achieves that while keeping runs working. Marking the variable sensitive, or moving the value to tfvars or locals, only relocates or redacts it; every copy remains in version control.

**How to reason it out**

1. Find where the secret currently lives: a committed default.
2. Ask whether each option removes it from version control.
3. Recall that sensitive = true redacts output but does not move the value.
4. Choose the option that supplies the value from outside the repository.

> **Exam tip:** Redacting a secret is not removing it: secrets come from outside the repository.

</details>

📖 Learn this topic: [Terraform Professional (002): Secrets, Rotation and Pipeline Identities](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-secrets-rotation-pipeline-identities/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 15

*Terraform security and governance*

**An engineer accidentally marked an HCP Terraform workspace variable as sensitive. It holds a non-secret value, the default region, which the team wants to see in the UI again. What must the engineer do?** Choose one.

- **a.** Delete the variable and create a new non-sensitive one with that key
- **b.** Read its value through the Variables API and save it as non-sensitive
- **c.** Ask an organization owner to reveal the value on the variable's page
- **d.** Edit the variable and clear its Sensitive setting, then save it

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ HCP Terraform documents that to change other attributes of a sensitive variable you delete it and create a replacement.
- **b** ❌ Sensitive variables are write-only: the Variables API does not return their values either.
- **c** ❌ No role can view a sensitive variable's value in the UI, owners included.
- **d** ❌ A sensitive variable's other attributes cannot be modified; only its value can be replaced, so the setting cannot be cleared in place.

**The concept.** Sensitive HCP Terraform variables are write-only: no user or API call can read them back, and their attributes cannot be edited.

**Why this is correct.** Marking a variable sensitive makes it write-only for everyone, including organization owners and API clients. Its value can be replaced, but its other attributes, such as the sensitive flag, cannot be changed. The documented route is to delete the variable and create a new one with the same key and the desired settings.

**How to reason it out**

1. Recall that sensitive means write-only for all users and the API.
2. Note that the sensitive flag is one of the attributes that cannot be edited.
3. Choose deleting and recreating the variable.

> **Exam tip:** A sensitive workspace variable can be replaced or deleted, never unmasked or edited back.

</details>

📖 Learn this topic: [Terraform Professional (002): Secrets, Rotation and Pipeline Identities](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-secrets-rotation-pipeline-identities/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 16

*Terraform security and governance*

**A security team at a company running about 200 HCP Terraform workspaces across several projects writes a policy that requires encryption on every storage bucket. The rule has to cover every existing workspace and any workspace created later, without anyone remembering to attach it. How should the team configure the policy set?** Choose one.

- **a.** Attach the policy set to each workspace that exists today
- **b.** Scope the policy set globally across the whole organization
- **c.** Add the rule as a precondition inside the shared bucket module
- **d.** Attach the policy set to the project with the most workspaces

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Covers today's workspaces only; every new workspace would need to be added by hand, which is the gap the team wants to close.
- **b** ✅ A globally scoped policy set is enforced on every workspace in the organization, including workspaces created after the set was configured.
- **c** ❌ A module precondition only protects callers of that module, and authors can change or bypass it; it is not an organization control.
- **d** ❌ Workspaces in the other projects would never be evaluated, so the rule would not be organization-wide.

**The concept.** Policy sets can be scoped globally, to projects, or to specific workspaces.

**Why this is correct.** An organization-wide baseline belongs in a globally scoped policy set: HCP Terraform enforces it on every workspace, present and future. Attaching the set to a list of workspaces or a single project leaves gaps that grow as teams add workspaces, and a module precondition only runs for configurations that call that module.

**How to reason it out**

1. Identify the requirement: every workspace, now and later.
2. Recall the scopes a policy set supports: global, projects, workspaces.
3. Note that workspace and project lists do not grow on their own beyond their scope.
4. Choose global scope for the organization baseline.

> **Exam tip:** Core compliance rules: one globally scoped policy set.

</details>

📖 Learn this topic: [Terraform Professional (002): Policy Rules, Overrides and Risky Changes](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-policy-rules-risky-changes/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 17

*Advanced module usage and registry practices*

**Five application teams each keep their own root configuration. Every one contains a near-identical group of about a dozen resources for a load-balanced web tier, and each security fix has to be copied by hand into all five. Which change best removes this duplication?** Choose one.

- **a.** Copy the resources into a shared .tf file that a pipeline syncs to each repo
- **b.** Give each team a separate CLI workspace inside one shared root directory
- **c.** Merge the five root configurations into one root configuration with one state
- **d.** Extract the web-tier resources into a versioned module that the teams call

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Syncing a file still produces five copies with no version or interface, and any local edit drifts silently.
- **b** ❌ CLI workspaces are for multiple state instances of the same configuration, not for different teams' different configurations.
- **c** ❌ One state for five teams' workloads couples their changes, locks and blast radius; it removes copies by removing team boundaries.
- **d** ✅ A module turns the repeated group into one maintained unit; a fix is made once and teams adopt it by moving to the new release.

**The concept.** A group of resources that is repeated across configurations and maintained by copy-paste is the classic signal to refactor into a module.

**Why this is correct.** The pain is duplicated code that must be fixed in five places. A module packages the web tier once, behind inputs and outputs, and each team calls a release of it, so a fix is written once. Merging everything into one state trades duplication for coupling, CLI workspaces solve a different problem (same configuration, several states) and syncing a file is still copy-paste.

**How to reason it out**

1. Name the problem: the same group of resources is maintained in five places.
2. Ask which option leaves exactly one copy of that group.
3. Reject options that only relocate the copies or couple the teams' states.
4. Choose the module that teams call by version.

> **Exam tip:** Repeated groups of resources maintained by hand are the strongest reason to extract a module.

</details>

📖 Learn this topic: [Terraform Professional (002): Refactoring into Modules and the Module Contract](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-refactoring-modules-module-contract/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 18

*Advanced module usage and registry practices*

**An engineer wants to call a module from the public Terraform Registry. Its registry page shows the namespace terraform-aws-modules, the module name vpc and the target provider aws. Which source argument should the module block use?** Choose one.

- **a.** source = "aws/terraform-aws-modules/vpc"
- **b.** source = "terraform-aws-modules/aws/vpc"
- **c.** source = "vpc/aws/terraform-aws-modules"
- **d.** source = "terraform-aws-modules/vpc/aws"

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This puts the provider first, so Terraform treats aws as the namespace and finds no such module.
- **b** ❌ This swaps the module name and the provider; Terraform would look for a module named aws for a provider named vpc.
- **c** ❌ This reverses the address, so the namespace, name and provider are all in the wrong positions.
- **d** ✅ Public registry addresses follow NAMESPACE/NAME/PROVIDER, and this places each part in that order.

**The concept.** Public registry module source addresses

**Why this is correct.** A public Terraform Registry module is addressed as NAMESPACE/NAME/PROVIDER: the publisher's namespace, the module's name, then the main provider it targets. Every other ordering points Terraform at a module that does not exist.

**How to reason it out**

1. Read the three parts from the registry page: namespace, name, provider.
2. Recall the public registry order: NAMESPACE/NAME/PROVIDER.
3. Pick the option that keeps that order.

> **Exam tip:** Public registry modules: NAMESPACE/NAME/PROVIDER.

</details>

📖 Learn this topic: [Terraform Professional (002): Registry Modules and terraform test](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-registry-modules-terraform-test/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 19

*HCP Terraform and Terraform Enterprise operations*

**A team manages vSphere clusters in a data centre whose firewall allows outbound traffic but blocks all inbound connections from the internet. They want plans and applies to run from HCP Terraform workspaces, with the usual run history and approvals in the HCP Terraform UI. Which workspace setup should they use?** Choose one.

- **a.** Local execution, with runs started from a server in the data centre
- **b.** Remote execution, with inbound rules allowing HCP Terraform's IPs
- **c.** Agent execution, with an agent pool running inside the data centre
- **d.** Remote execution, with the agent token set as a workspace variable

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Local mode runs Terraform on the machine itself; HCP Terraform keeps only state, so the run UI and approvals are lost.
- **b** ❌ Remote runs on HCP Terraform's workers would need inbound access to vCenter, which the firewall policy forbids.
- **c** ✅ Agents need only outbound connectivity to HCP Terraform, and runs still appear in the workspace with its history and approvals.
- **d** ❌ An agent token joins an agent to a pool; as a variable in a remote workspace it does nothing to reach the private network.

**The concept.** Choosing a workspace execution mode for private infrastructure

**Why this is correct.** Agent execution mode sends a workspace's runs to HCP Terraform agents in a pool you host. The agent opens only outbound connections to HCP Terraform, so a network that blocks inbound traffic can still be managed, and runs keep the normal HCP Terraform run history, approvals and logs. Remote mode would need HCP Terraform's workers to reach vCenter, and local mode gives up remote runs altogether.

**How to reason it out**

1. Note the constraint: outbound only, no inbound connections.
2. Note the requirement: runs, history and approvals in HCP Terraform.
3. Match it to agent execution, which runs inside the network and connects outbound.

> **Exam tip:** Private network plus HCP run UI = agent execution mode with an agent pool.

</details>

📖 Learn this topic: [Terraform Professional (002): Operating HCP Terraform and Tracking Usage and Cost](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-operating-hcp-terraform-usage-cost/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

## Question 20

*HCP Terraform and Terraform Enterprise operations*

**A team runs one configuration as three HCP Terraform workspaces, billing-dev, billing-stage and billing-prod. All three carry the same app = billing metadata, sit in the Billing project and were created before this directory was set up. Engineers want to switch between them from one working directory with terraform workspace select. Which workspaces block in the cloud block supports this?** Choose one.

- **a.** workspaces { project = "billing" }
- **b.** workspaces { tags = { app = "billing" } }
- **c.** workspaces { name = "billing-environments" }
- **d.** workspaces { prefix = "billing-environment-" }

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ project only says which project the workspaces live in; on its own it does not select a set of workspaces by name or tag.
- **b** ✅ Tags link the directory to every workspace that carries them, and the CLI can then list and select among those workspaces.
- **c** ❌ A name pins the directory to that one billing-environments workspace, and the workspace cannot be managed from the CLI.
- **d** ❌ prefix belongs to the older remote backend; the cloud block does not accept it.

**The concept.** Mapping one working directory to several workspaces

**Why this is correct.** The cloud block's workspaces.tags argument associates the working directory with all workspaces that carry the listed tags, so terraform workspace list and select work across billing-dev, billing-stage and billing-prod. A name ties the directory to one workspace. prefix is a remote-backend argument the cloud block does not support, and project narrows where workspaces live rather than which ones are chosen.

**How to reason it out**

1. Note the need: several workspaces, switched from the CLI.
2. Recall that name pins exactly one workspace.
3. Pick the tag-based selector, which matches a set of workspaces.

> **Exam tip:** cloud block: tags for a set of workspaces, name for exactly one.

</details>

📖 Learn this topic: [Terraform Professional: HCP Terraform Multi-Environment Workspaces, Version Upgrades and Policy as Code](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-hcp-workspaces-upgrades-policy-as-code/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)

---

[← Back to the Terraform Pro 002 study guide](README.md)
