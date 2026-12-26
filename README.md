# Terraform Pro 002 Study Guide: HashiCorp Certified: Terraform Infrastructure Engineer Professional (002)

A free, open study guide for the **HashiCorp Certified: Terraform Infrastructure Engineer Professional (002) (Terraform Pro 002)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Scalable Terraform configuration design](#domain-1-scalable-terraform-configuration-design)
  - [Domain 2: Terraform state and backend operations](#domain-2-terraform-state-and-backend-operations)
  - [Domain 3: Infrastructure lifecycle and operations](#domain-3-infrastructure-lifecycle-and-operations)
  - [Domain 4: CI/CD and automation workflows](#domain-4-cicd-and-automation-workflows)
  - [Domain 5: Terraform security and governance](#domain-5-terraform-security-and-governance)
  - [Domain 6: Advanced module usage and registry practices](#domain-6-advanced-module-usage-and-registry-practices)
  - [Domain 7: HCP Terraform and Terraform Enterprise operations](#domain-7-hcp-terraform-and-terraform-enterprise-operations)
- [How to study for Terraform Pro 002](#how-to-study-for-terraform-pro-002)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | Terraform Pro 002 |
| Level | Professional |
| Questions | Not yet published |
| Time limit | 90 min |
| Passing score | Pass / fail |
| Format | Multiple choice |
| Exam fee | $200 |
| Valid for | 2 years |

Exam details change. Always confirm them in the official [HashiCorp Terraform Infrastructure Engineer Professional (002) exam page](https://developer.hashicorp.com/certifications/terraform-infrastructure-engineer-professional) from HashiCorp.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Scalable Terraform configuration design](#domain-1-scalable-terraform-configuration-design) | 20% | 4 |
| 2 | [Terraform state and backend operations](#domain-2-terraform-state-and-backend-operations) | 13% | 3 |
| 3 | [Infrastructure lifecycle and operations](#domain-3-infrastructure-lifecycle-and-operations) | 22% | 5 |
| 4 | [CI/CD and automation workflows](#domain-4-cicd-and-automation-workflows) | 10% | 2 |
| 5 | [Terraform security and governance](#domain-5-terraform-security-and-governance) | 13% | 2 |
| 6 | [Advanced module usage and registry practices](#domain-6-advanced-module-usage-and-registry-practices) | 10% | 2 |
| 7 | [HCP Terraform and Terraform Enterprise operations](#domain-7-hcp-terraform-and-terraform-enterprise-operations) | 12% | 2 |

That is 7 domains and 20 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

HashiCorp does not publish domain weights. The figures here estimate each objective by its share of the official sub-objectives.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Scalable Terraform configuration design

**Weight: 20%.** Turning requirements into predictable, secure configuration: tracing variables, locals, outputs and for_each, predicting function results, advanced configuration, providers and the Terraform MCP server. HashiCorp publishes no weights; weight approximates the sub-objective share.

- [ ] **Requirements to predictable, secure configuration**
  <br>1a Translate business requirements into infrastructure code; 1b Predictable and secure Terraform configuration.
  - 📖 Lesson: [Terraform Professional (002): Turning Requirements into Predictable, Secure Configuration](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-professional-predictable-secure-configuration/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: Read requirements for timing, failure mode and persistence — those words decide which Terraform mechanism fits
  - Must know: No default means required; nullable = false rejects null on required inputs and makes null fall back to the default on optional ones
- [ ] **Tracing variables, locals, outputs and for_each**
  <br>1c Trace input variables, local values, and outputs to identify the source of a configuration issue; 1d Trace dynamic resources created with for_each.
  - 📖 Lesson: [Terraform Professional: Tracing Variables, Locals, Outputs and for_each](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-tracing-variables-locals-for-each/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: Last loaded wins: TF_VAR_ < terraform.tfvars < *.auto.tfvars (by filename) < -var/-var-file in order; the default is only a fallback.
  - Must know: Undeclared names: TF_VAR_ is silently ignored, a .tfvars file only warns, -var is an error — and every one of these sources sets root variables only.
- [ ] **Functions, expressions and advanced configuration**
  <br>1e Predict the value of an expression that uses a Terraform function; 1f Implement advanced configurations.
  - 📖 Lesson: [Terraform Professional (002): functions, expressions, dynamic blocks and custom conditions](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-functions-expressions-dynamic-blocks/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: merge() lets the last argument win and is shallow: pass values that must not be overridden last, and merge nested maps explicitly.
  - Must know: lookup() defaults a missing key, try()/can() catch a missing attribute path, coalesce() skips null and empty strings.
- [ ] **Providers and the Terraform MCP server**
  <br>1g Configure Terraform providers; 1h Use the Terraform MCP server to enhance development with AI coding agents.
  - 📖 Lesson: [Terraform Professional (002): configuring providers and the Terraform MCP server](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-providers-mcp-server/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: A resource or data block without a provider argument uses the unaliased default configuration; aliases are selected with provider = ..
  - Must know: If every block for a provider is aliased, Terraform creates an implied empty default configuration that unaliased resources and child modules use.

### Domain 2: Terraform state and backend operations

**Weight: 13%.** Remote backends and remote state, inspecting and managing state, remediating drift, and upgrading Terraform safely across environments. Weight approximates the sub-objective share.

- [ ] **Remote backends and remote state**
  <br>2a Create and manage Remote Backend and Remote State Configuration.
  - 📖 Lesson: [Terraform Professional: Remote Backends and Remote State](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-remote-backends-remote-state/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: Backend blocks accept literals only — no variables, locals, data sources or terraform.workspace — and a configuration has one backend, never alongside a cloud block.
  - Must know: Vary backend values per environment with -backend-config files or KEY=VALUE pairs at init; later options override earlier ones and the block. Only init accepts -backend-config.
- [ ] **Inspecting state and remediating drift**
  <br>2b Manage state and remediate drift; 2e Inspect Terraform state.
  - 📖 Lesson: [Terraform Professional: Inspecting State and Remediating Drift](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-state-inspection-drift-remediation/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: state list prints addresses (filter by prefix or -id), state show prints one instance's attributes, show takes a file path not an address, and output reads root outputs only.
  - Must know: for_each keys are quoted strings attached to the segment that repeats; wrap the whole address in single quotes on Unix shells.
- [ ] **Dependency chains and Terraform version upgrades**
  <br>2c Identify dependency chains before upgrades; 2d Upgrade Terraform versions across environments.
  - 📖 Lesson: [Terraform Professional: Dependency Chains and Version Upgrades](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-dependency-chains-version-upgrades/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: Only installing a different binary changes the Terraform release; required_version checks it, the lock file tracks providers only, and init -upgrade moves providers and modules.
  - Must know: The running CLI must satisfy every required_version in the module tree; an unmet one, even in a nested or registry module, stops Terraform before it acts.

### Domain 3: Infrastructure lifecycle and operations

**Weight: 22%.** Structuring and scaling projects, planning and applying changes, importing existing infrastructure, lifecycle management, multiple environments, troubleshooting, passing data and managing versions. Weight approximates the sub-objective share.

- [ ] **Scaling projects and multiple environments**
  <br>3a Manage and scale infrastructure projects; 3f Manage multiple infrastructure environments.
  - 📖 Lesson: [Terraform Professional: Scaling Projects and Multiple Environments](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-scaling-projects-multiple-environments/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: CLI workspaces share one configuration, backend and credentials; they fit temporary parallel copies, not environments that need separate credentials, access controls or state storage.
  - Must know: workspace select fails on a missing workspace unless -or-create is set; workspace new fails on an existing one and can seed state with -state.
- [ ] **Planning and applying changes**
  <br>3b Plan changes to infrastructure; 3c Apply changes to infrastructure.
  - 📖 Lesson: [Terraform Professional: Planning and Applying Infrastructure Changes](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-planning-applying-changes/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: terraform apply FILE executes exactly the saved plan: no approval prompt, recorded variable values (sensitive ones included), no re-planning and no planning options such as -var, -target or -refresh=false.
  - Must know: Run options such as -parallelism, -lock-timeout and -input=false are accepted with a saved plan because they change how it runs, not what it contains.
- [ ] **Importing infrastructure and managing its lifecycle**
  <br>3d Import existing infrastructure to an infrastructure project; 3e Manage infrastructure lifecycle.
  - 📖 Lesson: [Terraform Professional: Importing Infrastructure and Managing Its Lifecycle](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-import-infrastructure-lifecycle/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: Import blocks change state only when their reviewed plan is applied; terraform import writes state immediately with no plan, which can leave shared state ahead of the merged code.
  - Must know: The to address must match a declared managed resource instance exactly: module..., [n] for count, ["key"] for for_each, and the key on whichever block has for_each. Data sources cannot be imported.
- [ ] **Troubleshooting deployment issues**
  <br>3g Troubleshoot deployment issues.
  - 📖 Lesson: [Terraform Professional: Troubleshooting Deployment Issues with Logs, Validation, Locks and State Recovery](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-troubleshooting-deployment-issues/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: Classify the error first: configuration, initialization, state, platform API or provider plugin each have a different fix.
  - Must know: TF_LOG turns logging on and sets the level; TF_LOG_PATH only redirects it to a file and does nothing alone. TF_LOG=JSON is TRACE in JSON and its format is not stable.
- [ ] **Data between projects and provider/module versions**
  <br>3h Input and output data from infrastructure projects; 3i Manage provider and module versions.
  - 📖 Lesson: [Terraform Professional: Sharing Data Between Projects and Managing Provider and Module Versions](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-sharing-data-provider-module-versions/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: terraform output -raw handles only strings, numbers and booleans; use -json (with jq) for lists, maps and objects
  - Must know: terraform output -json without a name returns {name: {sensitive, type, value}}; with a name it returns the bare value

### Domain 4: CI/CD and automation workflows

**Weight: 10%.** Running Terraform in pipelines: pipeline functionality, deployment strategies, dynamic provider credentials and variable files. Weight approximates the sub-objective share.

- [ ] **CI/CD pipelines and deployment strategies**
  <br>4a Manage CI/CD pipeline functionality; 4b Understand deployment strategies.
  - 📖 Lesson: [Terraform Professional: CI/CD Pipelines and Deployment Strategies](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-cicd-pipelines-deployment-strategies/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: terraform fmt -check -recursive is the read-only formatting gate; add -diff for useful logs. Without -recursive, subdirectories are skipped; without -check, fmt rewrites files.
  - Must know: The plugin cache is not concurrency safe and is used only for packages that match lock-file checksums; offline runners need -plugin-dir or a filesystem_mirror-only provider_installation.
- [ ] **Dynamic provider credentials and variable files**
  <br>4c Manage multiple sets of dynamic provider credentials across teams, projects, and workspaces; 4d Overwrite Terraform variables using auto.tfvars / .tfvars.
  - 📖 Lesson: [Terraform Professional (002): Dynamic Provider Credentials and Variable Files](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-dynamic-credentials-variable-files/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: AWS dynamic credentials need TFC_AWS_PROVIDER_AUTH=true and a role ARN, set as environment variables; no STS call at all means the switch is missing, a denied call means the trust policy is wrong
  - Must know: The sub claim is organization:ORG:project:PROJECT:workspace:WORKSPACE:run_phase:PHASE; wildcard it only with StringLike and always check aud and the organization

### Domain 5: Terraform security and governance

**Weight: 13%.** Secrets handling and rotation, securing pipeline identities, organisation and team policy rules, and catching risky changes. Weight approximates the sub-objective share.

- [ ] **Secrets and pipeline identities**
  <br>5a Identify best practices for secrets; 5b Use secret rotation and integration with secrets management tools; 5c Secure CI/CD pipeline identities and access.
  - 📖 Lesson: [Terraform Professional (002): Secrets, Rotation and Pipeline Identities](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-secrets-rotation-pipeline-identities/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: sensitive = true redacts output; it never keeps a value out of state — only ephemeral sources feeding write-only arguments do
  - Must know: CLI-driven runs upload the directory filtered by .terraformignore (not .gitignore) and load uploaded *.auto.tfvars files
- [ ] **Policy rules and risky infrastructure changes**
  <br>5d Establish core compliance/policy rules along with Team/Project specific policies; 5e Identify and mitigate risky infrastructure changes.
  - 📖 Lesson: [Terraform Professional (002): Policy Rules, Overrides and Risky Changes](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-policy-rules-risky-changes/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: Organization baselines go in a globally scoped policy set; team rules go in extra sets scoped to a project, workspace or tag.
  - Must know: Every policy set in scope is evaluated independently, so a team's own set can never relax a global rule; exemptions are exclusions on the set that fails.

### Domain 6: Advanced module usage and registry practices

**Weight: 10%.** When to extract a module, the module contract, building with the Terraform registry, and validating modules with terraform test. Weight approximates the sub-objective share.

- [ ] **Refactoring into modules and the module contract**
  <br>6a Understand when to refactor a Terraform configuration into a module; 6b Understand the contract of a Terraform module.
  - 📖 Lesson: [Terraform Professional (002): Refactoring into Modules and the Module Contract](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-refactoring-modules-module-contract/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: Write a module when resources are used together and repeated, or when standards must be enforced; avoid thin wrappers around one resource type.
  - Must know: Reuse across repositories with independent upgrades needs versioned releases that callers pin, not a local path or a branch reference.
- [ ] **The Terraform registry and module tests**
  <br>6c Use the Terraform registry to build or update a configuration; 6d Validate modules with Terraform unit tests.
  - 📖 Lesson: [Terraform Professional (002): Registry Modules and terraform test](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-registry-modules-terraform-test/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: Public registry addresses are NAMESPACE/NAME/PROVIDER; private ones add the hostname: HOSTNAME/ORG/NAME/PROVIDER; // selects a nested module
  - Must know: version works only with registry sources, and any change to source or version needs terraform init; the lock file covers providers, not modules

### Domain 7: HCP Terraform and Terraform Enterprise operations

**Weight: 12%.** Operating HCP Terraform: usage and cost tracking, multi-environment configuration, upgrading Terraform across workspaces and policy as code in the pipeline. Weight approximates the sub-objective share.

- [ ] **Operating HCP Terraform and tracking usage and cost**
  <br>7a Understand how to operate HCP Terraform; 7b Track resource usage and cost.
  - 📖 Lesson: [Terraform Professional (002): Operating HCP Terraform and Tracking Usage and Cost](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-operating-hcp-terraform-usage-cost/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: Agent execution = private network with the full HCP Terraform run pipeline; agents connect outbound only.
  - Must know: Local execution keeps state storage, locking and sharing but drops variables, variable sets, notifications, health assessments, policies and run tasks.
- [ ] **Multi-environment workspaces, upgrades and policy as code**
  <br>7c Implement multi-environment configuration; 7d Upgrade Terraform versions across workspaces; 7e Define Policy as Code in a CI/CD pipeline.
  - 📖 Lesson: [Terraform Professional: HCP Terraform Multi-Environment Workspaces, Version Upgrades and Policy as Code](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/terraform-pro-hcp-workspaces-upgrades-policy-as-code/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
  - Must know: cloud block tags map a directory to every workspace carrying all listed tags and allow CLI workspace commands; name pins one workspace and disables them.
  - Must know: TF_CLOUD_ORGANIZATION, TF_CLOUD_HOSTNAME and TF_CLOUD_PROJECT fill omitted cloud block settings; TF_WORKSPACE selects but never creates a workspace; TFE_* variables belong to the tfe provider.

## How to study for Terraform Pro 002

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [Terraform Pro 002 revision notes](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide), free with an account.
2. **Practice straight after reading.** Answer [Terraform Pro 002 practice questions](https://www.savemycert.com/practice/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [Terraform Pro 002 mock exam](https://www.savemycert.com/mocks/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [Terraform Pro 002 cheat sheet](https://www.savemycert.com/cheat-sheet/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked Terraform Pro 002 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [HashiCorp Terraform Infrastructure Engineer Professional (002) exam page](https://developer.hashicorp.com/certifications/terraform-infrastructure-engineer-professional): the official source (HashiCorp)
- [Terraform Pro 002 certification overview](https://www.savemycert.com/certifications/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide)
- [Terraform Pro 002 revision notes](https://www.savemycert.com/revision/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide): every lesson, free with an account
- [Terraform Pro 002 practice questions](https://www.savemycert.com/practice/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide): with an explanation on every option
- [Terraform Pro 002 mock exams](https://www.savemycert.com/mocks/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [Terraform Pro 002 cheat sheet](https://www.savemycert.com/cheat-sheet/terraform-infrastructure-engineer-professional/?utm_source=github&utm_medium=readme&utm_campaign=terraform-pro-002-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by HashiCorp. HashiCorp Certified: Terraform Infrastructure Engineer Professional (002) and Terraform Pro 002 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
