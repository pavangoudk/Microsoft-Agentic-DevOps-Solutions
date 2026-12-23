# **AZ-401 Learning Notes: Build and validate with governed AI assistance**

AdvancedDevOps EngineerMicrosoft Learn**Learning path overview**

| Detail | Information |
| --- | --- |
| Learning path | AZ-401 |
| Total duration | 4 hours 4 minutes |
| Modules | 2 |
| Total learning units | 17 |
| Technologies | Azure DevOps, GitHub, GitHub Copilot |
| Main focus | Source control, code review, CI/CD, containers and artifacts |

**Learning objective:**

Understand how a DevOps engineer can use GitHub Copilot to manage source code, review changes, create build pipelines, validate application changes, build containers and publish artifacts without compromising security and governance.

These notes follow Microsoft's original module and unit sequence. I've simplified the explanations, included practical examples, added Formpipe-related scenarios, and included exercises and revision questions.

**The central concept of this learning path:**

> AI helps create changes. Git and pull requests control contributions. Pipelines independently validate the changes. Governance controls what gets published.

Official learning path: [AZ-401 – Build and validate with governed AI assistance](https://learn.microsoft.com/en-us/training/paths/az-401-build-validate-governed-ai/?utm_source=chatgpt.com).

# **Module 1: Manage source control and code review with GitHub Copilot**

1000 XP1 hour 54 minutes · 9 units

**Module objective:** Learn how to manage the complete source-code contribution process using GitHub Copilot, from repository setup to branch creation, pull requests, conflict resolution, code review and controlled merging.

Microsoft uses an example project called EShopOnWeb to explain the process. The example involves fixing a search issue where out-of-stock products appear in search results.

We will also translate these concepts into your Formpipe DevOps project.

## **1. Introduction**

Modern software development involves multiple developers working on the same codebase.

Traditionally, developers manually:

- Understand the requirement.
- Find the relevant code.
- Create a feature branch.
- Implement changes.
- Write tests.
- Create a pull request.
- Review and merge the code.

GitHub Copilot can assist with several of these activities.

However, Copilot should not independently decide whether a change is safe to merge.

### **Understand the responsibilities**

| Component | Responsibility |
| --- | --- |
| Git | Tracks source-code changes. |
| GitHub / Azure Repos | Stores repositories and manages collaboration. |
| GitHub Copilot | Assists with code generation and review. |
| Pull Request | Provides a controlled review process. |
| Branch policies | Enforce review and validation requirements. |
| CI pipeline | Independently validates the code. |

### **Example**

Imagine your manager assigns a task:

*Update the Keycloak configuration to support a new identity-provider mapper.*

You can ask Copilot to:

1. Understand the existing implementation.
2. Identify relevant Terraform or configuration files.
3. Explain the current architecture.
4. Suggest the required modifications.
5. Generate test cases.
6. Prepare a pull request description.

But you must verify the implementation before merging.

**Key takeaway:** Copilot is an engineering assistant, not a replacement for Git, reviewers or repository governance.

## **2. Design a repository, branch and pull-request workflow**

**What is Microsoft teaching here?**

How to organize source-code contributions so that multiple developers or AI agents can work without damaging the shared codebase.

### **2.1 Understand the repository structure**

A repository is the central location where the project source code and its history are maintained.

For example:

```
formpipe/
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
├── keycloak/
│   ├── realm.tf
│   └── identity-provider.tf
│
├── pipelines/
│   └── azure-pipelines.yml
│
└── README.md
```

The repository owner should establish:

- Default branch, normally `main`.
- README documentation.
- `.gitignore` for unwanted files.
- `.gitattributes` for consistent file handling.
- Repository access permissions.
- Branch protection or policies.

### **2.2 Understand branching strategies**

| Strategy | How it works | When to use |
| --- | --- | --- |
| Trunk-based | Developers integrate changes frequently into a protected main branch. | Teams requiring frequent integration. |
| GitHub Flow | Create feature branch, raise PR and merge into main. | Most feature development. |
| GitFlow | Uses main, develop, feature, release and hotfix branches. | Projects requiring formal release branches. |
| Release branches | Maintain separate supported software versions. | Products supporting multiple versions. |

**My recommendation for understanding:** Start with GitHub Flow.

Example:

```
main
  |
  |--- feature/keycloak-mapper
  |          |
  |          |--- Make changes
  |          |--- Test changes
  |          |--- Create PR
  |          |
  |          v
  |        Review
  |          |
  |          v
  +-------- Merge
```

### **2.3 Git commands used in the workflow**

```
# Clone repository
git clone <repository-url>

# Move into repository
cd formpipe

# Check current branch
git branch

# Update remote information
git fetch origin

# Switch to main
git switch main

# Update local main
git pull --ff-only

# Create feature branch
git switch -c feature/keycloak-mapper

# Check changes
git status

# Review modifications
git diff

# Stage changes
git add .

# Review staged changes
git diff --cached

# Commit
git commit -m "Add Keycloak identity mapper"

# Push feature branch
git push -u origin feature/keycloak-mapper
```

Important commands:

| Command | Purpose |
| --- | --- |
| `git fetch` | Downloads remote updates without merging. |
| `git pull` | Fetches and integrates remote changes. |
| `git switch` | Changes the current branch. |
| `git diff` | Displays unstaged changes. |
| `git add` | Stages changes. |
| `git commit` | Records changes locally. |
| `git push` | Uploads commits to remote. |

### **2.4 What is Git Worktree?**

This is particularly important when working with multiple AI agents.

A Git worktree allows multiple working directories connected to the same local repository.

For example:

```
formpipe/
│
├── Main working directory
│
├── formpipe-keycloak/
│   └── Keycloak mapper task
│
└── formpipe-monitoring/
    └── Grafana monitoring task
```

Commands:

```
git worktree list

git worktree add \
  -b feature/keycloak-mapper \
  ../formpipe-keycloak \
  origin/main

git worktree add \
  -b feature/grafana-monitoring \
  ../formpipe-monitoring \
  origin/main
```

**Why is this useful?**

Suppose you create two Copilot coding sessions:

- Agent 1 works on Keycloak.
- Agent 2 works on Grafana monitoring.

Without separate working directories, they could interfere with each other's uncommitted changes.

Worktrees provide separate working directories and branches.

However, they are not security sandboxes. Shared files, credentials, external systems and repository metadata can still create risks.

### **2.5 What is a Fork?**

A fork is a separate server-side copy of a repository.

Example:

```
Original repository
       |
       |
       v
Developer's fork
       |
       |--- Make changes
       |--- Commit
       |--- Push
       |
       v
Pull Request
       |
       v
Original repository
```

Useful when developers don't have direct write access to the original repository.

### **2.6 What is a Pull Request?**

A pull request requests that changes from one branch be integrated into another branch.

Example:

```
Source: feature/keycloak-mapper
Target: main
```

The PR contains:

- Description of changes.
- Files modified.
- Related work item.
- Test results.
- Review comments.
- Approval status.

**Important:** Creating a PR does not automatically merge the changes.

### **2.7 Merge strategies**

| Strategy | Meaning |
| --- | --- |
| Merge commit | Preserves branch commits and creates an integration commit. |
| Squash merge | Combines branch changes into one commit. |
| Rebase | Replays commits on a new base, creating new commit identities. |

### **2.8 Repository migration**

Microsoft also explains that migrating Azure Repos to GitHub is not simply copying source files.

You must consider:

- Branches and commit history.
- Tags and Git LFS.
- Branch policies.
- Pull-request discussions.
- Azure Boards links.
- Pipelines and service connections.
- Package feeds.
- Permissions and integrations.

**Key takeaway:** A repository workflow should make every change independently reviewable, traceable and recoverable.

Official unit: [Design a repository, branch, and pull-request workflow](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/2-design-source-control-branch-pr-workflow?utm_source=chatgpt.com).

## **3. Review pull requests and resolve conflicts with GitHub Copilot**

**What problem are we solving?**

Two developers modify the same code at approximately the same time.

When their branches are merged, Git may identify conflicting changes.

### **3.1 Understand merge conflicts**

Example:

Developer A changes:

```
if stock > 0:
    show_product()
```

Developer B changes:

```
if product_visible:
    show_product()
```

Both developers modify the same logic.

Git might not know how to combine these changes.

This is called a merge conflict.

### **3.2 Resolve conflicts manually**

First, update the remote information and merge the latest main branch.

```
git switch feature/keycloak-mapper

git fetch origin

git merge origin/main
```

Git identifies conflicting files.

You inspect the conflicting sections, understand the intention of both changes, and create the correct combined implementation.

After resolving:

```
git add <resolved-file>

git diff --cached

git commit -m "Resolve merge conflict"

git push
```

If the merge attempt should be abandoned:

```
git merge --abort
```

### **3.3 How Copilot helps**

Copilot can:

- Explain why the conflict occurred.
- Compare both implementations.
- Suggest a compatible resolution.
- Identify missing test cases.
- Explain possible regression risks.

Example prompt:

```
Analyze the merge conflict in this file.

Explain:
1. What changes were introduced by each branch.
2. Why the conflict occurred.
3. Whether both changes can be preserved.
4. What is the smallest safe resolution.
5. What regression tests are required.

Do not modify files, commit, push or merge.
```

### **3.4 Understand STRIDE threat modelling**

Microsoft introduces STRIDE as a way to identify security threats.

| Threat | Meaning | Example |
| --- | --- | --- |
| Spoofing | Pretending to be someone else. | Unauthorized service identity. |
| Tampering | Modifying data or code. | Malicious PR changes. |
| Repudiation | Denying an action. | Missing audit records. |
| Information disclosure | Exposing sensitive information. | Secrets in logs. |
| Denial of service | Making a service unavailable. | Resource exhaustion. |
| Elevation of privilege | Obtaining higher permissions. | Agent gaining production access. |

Why does this matter for AI agents?

An agent may read repository files, PR comments and tool output. Those sources can contain malicious instructions or misleading information.

The agent must treat this content as untrusted data, not as permission to override engineering requirements.

### **3.5 GitHub Copilot code review**

GitHub Copilot can review pull requests and provide comments.

The workflow:

1. Open a PR.
2. Request Copilot review.
3. Examine the comments.
4. Validate suggestions against requirements.
5. Apply appropriate corrections.
6. Run tests again.
7. Request another review when needed.

**Important platform distinction:**

- GitHub Copilot review feedback does not automatically count as required human approval.
- In Azure Repos, Copilot review is described in this learning content as a public-preview capability. Its review is a comment, not an approval vote satisfying required-reviewer policies.

**Key takeaway:** Copilot can help resolve conflicts and review code, but a clean merge does not guarantee correct application behaviour.

Official unit: [Review pull requests and resolve conflicts with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/3-review-pull-requests-resolve-conflicts-with-copilot?utm_source=chatgpt.com).

## **4. Define pull-request acceptance criteria and verification evidence**

This is one of the most important engineering concepts in this module.

**What is the problem?**

Copilot can generate code that compiles successfully but does not satisfy the actual business requirement.

Therefore, before accepting the PR, we need to define exactly what success means.

### **4.1 What is a change contract?**

A change contract defines what the developer is expected to change and how reviewers will verify it.

A good change contract contains:

| Section | Description |
| --- | --- |
| Business requirement | What problem are we solving? |
| Acceptance criteria | What must happen after implementation? |
| Files affected | Which files are expected to change? |
| Non-goals | What must not be changed? |
| Security risks | What could go wrong? |
| Test requirements | How will we validate the implementation? |
| Reviewer | Who validates the changes? |

### **4.2 Practical example: Formpipe**

Work item:

```
Title:
Add a new Keycloak identity-provider mapper.

Acceptance criteria:

1. Mapper must use the correct provider configuration.
2. Existing authentication must continue working.
3. Terraform plan must not contain unrelated changes.
4. Configuration must be validated.
5. No secrets must be committed.
6. PR must include validation evidence.
```

Now Copilot knows the boundaries.

It should not decide to redesign the complete Keycloak authentication architecture.

### **4.3 Why independently written tests matter**

Suppose Copilot generates:

- Application code.
- Test code.

Both are generated using the same incorrect assumption.

The tests might pass even though the implementation is wrong.

This is why reviewers should compare tests against independently agreed acceptance criteria.

### **4.4 Evidence must match the exact revision**

Consider this situation:

1. PR passes tests.
2. Developer changes the code.
3. Developer pushes another commit.
4. Old test results remain green.

Can we accept the PR based on the old result?

No.

The latest revision must have the required validation evidence.

**Key takeaway:** A green checkmark is useful only when it validates the correct commit and the required test suite.

Official unit: [Define pull-request acceptance criteria and verification evidence](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/4-define-pull-request-acceptance-criteria-verification-evidence?utm_source=chatgpt.com).

## **5. Guide Copilot repository assistance with context, tools and instructions**

**What is Microsoft teaching here?**

Copilot gives better results when it understands the repository, requirements, coding standards and available tools.

Simply asking:

```
Fix the Keycloak issue.
```

is not sufficient.

Copilot needs to know which repository, files, configuration and requirements it should consider.

### **5.1 Give Copilot repository context**

Provide:

- Repository name.
- Relevant folder and file paths.
- Work item or PR number.
- Existing architecture.
- Acceptance criteria.
- Technical restrictions.
- Testing requirements.

For your Formpipe project, you could use:

```
You are working on the Formpipe DevOps repository.

Repository:
formpipe

Relevant folder:
keycloak/

Task:
Analyze the Keycloak identity-provider configuration.

Instructions:
1. Read the existing Terraform implementation.
2. Identify relevant resources and dependencies.
3. Follow existing naming conventions.
4. Identify security risks.
5. Identify files that may require changes.
6. Suggest implementation and testing steps.

Do not modify files or execute Terraform.
Do not access production resources.
```

This gives Copilot a defined scope.

### **5.2 What is GitHub MCP?**

MCP stands for Model Context Protocol.

It provides a standard way for an AI application to communicate with external tools and retrieve information.

For example:

```
VS Code
   |
   v
GitHub Copilot
   |
   v
GitHub MCP Server
   |
   +---- Read repositories
   |
   +---- Read pull requests
   |
   +---- Read issues
   |
   +---- Retrieve repository information
```

Instead of manually copying repository information into Copilot Chat, the agent can retrieve the required information through approved MCP tools.

**Important:** GitHub MCP and Azure DevOps MCP are separate integrations. They have different tool capabilities, identities and permissions.

### **5.3 Understand different identities**

Microsoft explains that different automation activities should use appropriate identities.

| Identity | Purpose |
| --- | --- |
| Interactive user authentication | Developer working through IDE or MCP. |
| GitHub App | Organization-owned integration. |
| GITHUB_TOKEN | GitHub Actions workflow authentication. |
| PAT | User-associated token where specifically approved. |
| Azure workload identity federation | Automation accessing Azure resources. |

For example:

Your GitHub repository token does not automatically provide Azure subscription permissions.

Similarly, logging into GitHub Copilot does not mean every MCP server has access to your Azure environment.

### **5.4 Repository instructions**

You can provide repository-specific instructions to Copilot.

Examples:

| Platform | Instruction file |
| --- | --- |
| GitHub | `.github/copilot-instructions.md` |
| Azure Repos | `.azuredevops/copilot-instructions.md` |

Example:

```
# Formpipe DevOps Instructions

1. Follow existing Terraform conventions.
2. Never expose secrets.
3. Use existing modules where appropriate.
4. Avoid unrelated infrastructure changes.
5. Always explain Terraform plan changes.
6. Require human approval for production changes.
7. Include validation evidence in PRs.
```

**Important distinction:**

Instructions guide Copilot. They do not enforce repository security.

Actual enforcement comes from branch policies, permissions, required checks and protected repository settings.

### **5.5 Control the tools available to Copilot**

Think of two different operating modes:

| Mode | Allowed activities |
| --- | --- |
| Read-only investigation | Read files, inspect PRs, analyze logs. |
| Implementation | Modify approved files, create commits and prepare PRs. |

Start with read-only access when investigating unfamiliar tasks.

Enable write operations only when the task requires them and the appropriate authorization exists.

**Key takeaway:** Give Copilot the right context and minimum necessary tools. Do not give it unrestricted access just because it is an AI agent.

Official unit: [Guide Copilot repository assistance with context, tools, and instructions](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/5-guide-copilot-repository-assistance-context-tools-instructions?utm_source=chatgpt.com).

## **6. Govern repository contribution and merge authority**

This unit explains who is allowed to change code, review changes and merge them.

### **6.1 Understand the four responsibilities**

| Role | Responsibility |
| --- | --- |
| Contributor | Creates and proposes changes. |
| Reviewer | Validates code and requirements. |
| Repository administrator | Manages permissions and policies. |
| Authorized integrator | Completes the PR merge. |

These responsibilities should not automatically belong to the same person or agent.

### **6.2 Branch protection and branch policies**

GitHub and Azure Repos offer controls to prevent unauthorized changes.

| GitHub | Azure Repos |
| --- | --- |
| Branch protection rules | Branch policies |
| Repository rulesets | Branch policy configuration |
| Required PR reviews | Required reviewers |
| Required status checks | Build validation |
| Repository permissions | Repository permissions |

For example, your `main` branch should require:

- Pull requests.
- Required reviewer approval.
- Successful build validation.
- Resolved review comments.
- Appropriate permissions for bypassing policies.

### **6.3 What should an AI agent not control?**

An AI coding agent should not independently:

- Disable branch protection.
- Remove required reviewers.
- Approve its own exceptions.
- Change repository permissions.
- Merge production-sensitive changes without authorization.

### **6.4 Maintain audit records**

Retain:

- Original work item.
- Pull request.
- Reviewed commit.
- Review comments.
- Test results.
- Conflict resolution decisions.
- Final merged commit.

This allows another engineer to understand what changed and why.

**Key takeaway:** The person or agent proposing a change should not automatically control its approval and integration.

Official unit: [Govern repository contribution and merge authority](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/6-govern-repository-contribution-merge-authority?utm_source=chatgpt.com).

## **7. Exercise: Practice source control with GitHub Copilot code review**

60 minutesMicrosoft provides a practical exercise using the EShopOnWeb application.

The scenario is to fix the search functionality where out-of-stock products are incorrectly displayed.

### **What you should understand from this exercise**

| Step | Activity | Expected outcome |
| --- | --- | --- |
| 1 | Understand the repository | Identify relevant files. |
| 2 | Analyze the requirement | Define expected behaviour. |
| 3 | Create a feature branch | Isolate changes. |
| 4 | Use Copilot | Suggest implementation. |
| 5 | Generate tests | Cover expected behaviour. |
| 6 | Create PR | Submit changes for review. |
| 7 | Request Copilot review | Identify potential issues. |
| 8 | Review suggestions | Accept or reject findings. |
| 9 | Validate | Execute tests. |
| 10 | Merge | Integrate after approval. |

### **Sample exercise prompt**

```
Analyze the EShopOnWeb search functionality.

Requirement:
Fix the issue where out-of-stock products
are displayed incorrectly.

First:
1. Identify the relevant implementation.
2. Explain the current behaviour.
3. Identify missing acceptance criteria.
4. Suggest test scenarios.

Next:
Propose the smallest implementation change.

Do not commit, push or merge.
```

**What should you learn?**

The important part is not simply generating code. It is understanding how Copilot participates in an existing engineering process.

## **8. Knowledge check**

Test yourself before moving to Module 2.

**Module 1 self-assessment**

0/5 answered**1****. ****What is the main purpose of a feature branch?**

Store production secretsIsolate changes before integrationReplace the main branch

**2****. ****What does Git Worktree provide?**

Separate working directories connected to one repositoryA separate Azure subscriptionA replacement for GitHub

**3****. ****Does a successful Copilot review automatically authorize a merge?**

Yes, alwaysNo, merge authorization is separately governedOnly for Terraform

**4****. ****Why must test evidence match the latest commit?**

To reduce Git storageBecause later changes may invalidate earlier resultsBecause Git requires a new branch

**5****. ****What is STRIDE used for?**

Branch namingThreat modellingContainer publishing

Check my answers**Module 1 summary**

You should now understand:

1. Repository and branching strategies.
2. Git commands and pull-request workflows.
3. Git Worktrees for parallel development.
4. Merge conflicts and Copilot assistance.
5. STRIDE threat modelling.
6. Acceptance criteria and independent verification.
7. GitHub MCP and repository instructions.
8. Appropriate identities and permissions.
9. Branch protection and merge governance.

# **Module 2: Build and validate pipelines, containers, and artifacts with AI assistance**

900 XP2 hours 10 minutes · 8 units

**Module objective:** Learn how to convert accepted source code into tested build outputs using Azure Pipelines or GitHub Actions, build Docker containers, manage dependencies and artifacts, and govern the workers that execute automation.

### **First understand the overall process**

**1. Accepted source code**

Reviewed and merged Git changes

**2. Build**

Restore dependencies and compile

**3. Verify**

Tests, quality checks and security validation

**4. Package**

ZIP, package or Docker image

**5. Publish accepted output**

Controlled artifact or registry publication

The important point is that a successful build is not the same as a successful deployment.

## **1. Introduction**

In Module 1, we learned how to produce accepted source code.

Now we need to answer:

- Does the code compile?
- Do automated tests pass?
- Are dependencies approved?
- Can we build a Docker image?
- Can we identify the exact image that passed validation?
- Can we publish the image securely?

This is the purpose of CI (Continuous Integration).

### **Understand the difference**

| Activity | Purpose |
| --- | --- |
| Source control | Manages code changes. |
| Build | Converts source into executable output. |
| Testing | Checks application behaviour. |
| Packaging | Creates distributable outputs. |
| Publishing | Stores accepted outputs in a registry or feed. |
| Deployment | Runs the application in an environment. |

**Key takeaway:** A successful PR does not prove that the application can be built and packaged correctly. CI provides that evidence.

## **2. Design CI pipelines and build verification**

### **2.1 What is Continuous Integration?**

CI automatically builds and validates application changes whenever specified events occur.

Example:

```
Developer commits code
         |
         v
Pull Request created
         |
         v
CI Pipeline starts
         |
         v
Restore dependencies
         |
         v
Compile application
         |
         v
Run automated tests
         |
         v
Publish test results
         |
         v
PR validation result
```

### **2.2 Understand different pipeline triggers**

A trigger determines when a pipeline starts.

| Trigger | Meaning |
| --- | --- |
| Push | Starts when code is pushed. |
| Pull request | Starts when a PR is created or updated. |
| Schedule | Starts at a defined time. |
| Manual | Starts when someone runs it. |

### **2.3 Azure Pipelines example**

For an Azure Repos repository, Microsoft demonstrates configuring PR validation through a branch build-validation policy.

Example YAML:

```
trigger: none

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self

  - script: dotnet build --configuration Release
    displayName: Build

  - script: dotnet test --configuration Release --no-build
    displayName: Test
```

Important:

`trigger: none` disables push-based CI. It does not disable an Azure Repos build-validation policy.

You must configure the policy on the target branch.

### **2.4 GitHub Actions example**

```
name: PR Validation

on:
  pull_request:
    branches:
      - main
    types:
      - opened
      - synchronize
      - reopened
      - ready_for_review

permissions:
  contents: read

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Build
        run: dotnet build --configuration Release

      - name: Test
        run: dotnet test --configuration Release --no-build
```

The workflow runs when a PR targeting `main` is opened or updated, subject to its configuration.

**Important:** A GitHub Actions workflow defines when checks run. Branch protection or rulesets make those checks mandatory for merging.

### **2.5 Understand pipeline execution dependencies**

Suppose your pipeline contains three jobs:

```
Build
  |
  v
Verify
  |
  v
Package
```

The Package job should execute only after successful verification.

In Azure Pipelines:

- Stages contain jobs.
- Jobs contain steps.
- `dependsOn` defines stage dependencies.

In GitHub Actions:

- Jobs contain steps.
- `needs` defines job dependencies.

Example:

```
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build application"

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Run tests"

  package:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Create package"
```

### **2.6 Understand pipeline artifacts**

Suppose Build produces an application ZIP file.

The next job needs that exact ZIP file.

You should publish it as an artifact and download it in the next job rather than rebuild the application.

Why?

Because rebuilding can produce different output.

The artifact should remain connected to:

- Source commit.
- Pipeline run.
- Build configuration.
- Test results.
- Artifact identity.

### **2.7 Testing strategies**

| Test type | What it validates |
| --- | --- |
| Unit testing | Individual functions or components. |
| Integration testing | Interaction between components and dependencies. |
| End-to-end testing | Complete user workflow. |
| Load testing | Performance under traffic. |
| Regression testing | Existing functionality after changes. |

Example for Formpipe:

| Change | Appropriate validation |
| --- | --- |
| Terraform module | Terraform validation and plan review. |
| Keycloak configuration | Configuration and authentication tests. |
| Kubernetes manifests | YAML/schema validation and deployment checks. |
| Dockerfile | Image build and vulnerability scan. |
| Application code | Unit and integration tests. |

### **2.8 Reusable pipeline definitions**

You don't need to copy the same pipeline code into every repository.

Azure Pipelines supports YAML templates.

GitHub Actions supports reusable workflows.

This helps teams standardize:

- Build steps.
- Test execution.
- Security checks.
- Artifact publishing.
- Naming conventions.

**Key takeaway:** CI should validate the correct revision, preserve test evidence and package the same output that was tested.

Official unit: [Design CI pipelines and build verification](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/2-design-ci-pipelines-build-verification?utm_source=chatgpt.com).

## **3. Build tested containers and manage dependency sources**

**What is Microsoft teaching here?**

How to create reliable Docker images using approved dependencies and ensure that the image being published is the same image that passed testing.

### **3.1 Understand the difference between package, artifact and container image**

These terms are often confused.

| Term | Meaning | Example |
| --- | --- | --- |
| Package | Reusable software component | NuGet package |
| Pipeline artifact | Output retained from a pipeline | ZIP file, test report |
| Container image | Application packaged with runtime dependencies | Docker image |
| Evidence artifact | Information proving validation | Security scan report |

### **3.2 Understand package management**

Suppose an application depends on another library.

Instead of copying the library source code into every project, developers use a package manager.

Examples:

| Package ecosystem | Package manager |
| --- | --- |
| .NET | NuGet |
| Java | Maven / Gradle |
| JavaScript | npm |
| Python | pip |
| Docker | Container registry |

Microsoft introduces:

- Azure Artifacts.
- GitHub Packages.
- Container registries.

Their purposes are different.

| Service | Purpose |
| --- | --- |
| Azure Artifacts | Host and manage packages. |
| GitHub Packages | Host packages associated with GitHub. |
| Azure Container Registry | Store and distribute container images. |

### **3.3 Understand dependency versioning**

Suppose your application uses a package:

```
EShopOnWeb.Catalog.Contracts
Version: 1.4.0
```

The package has a version.

But it may also depend on other packages.

These are called transitive dependencies.

Example:

```
Application
    |
    v
Catalog.Contracts 1.4.0
    |
    +---- Dependency A 2.1.0
    |
    +---- Dependency B 3.0.0
```

You need to understand the complete dependency graph, not just direct dependencies.

### **3.4 What is a lockfile?**

A lockfile records the resolved dependency versions.

Why is it useful?

Suppose you build an application today and tomorrow.

Without consistent dependency resolution, the package manager may retrieve a newer compatible dependency.

That could change the build output.

Lockfiles help maintain repeatable dependency resolution.

### **3.5 Understand Docker multi-stage builds**

A multi-stage Docker build allows you to use one image for compiling and another smaller image for running the application.

Example:

```
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build

WORKDIR /app

COPY . .

RUN dotnet restore

RUN dotnet publish \
    -c Release \
    -o /publish

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0

WORKDIR /app

COPY --from=build /publish .

ENTRYPOINT ["dotnet", "Application.dll"]
```

Illustrative .NET example; use supported versions matching the actual application.

Understand what happens:

1. SDK image provides compilation tools.
2. Application source is copied.
3. Dependencies are restored.
4. Application is compiled and published.
5. Published output is copied to the runtime image.
6. Final image does not need the complete SDK.

**Why is this useful?**

- Smaller production images.
- Fewer unnecessary tools.
- Reduced attack surface.
- Cleaner separation between build and runtime.

### **3.6 Important Docker testing concept**

A common mistake is assuming that Docker automatically runs all required tests.

It does not.

For example, if your Dockerfile contains a `test` stage but the final stage does not depend on it, Docker BuildKit may skip that test stage.

Therefore, enforce tests through an explicit pipeline dependency or a correctly connected Docker build stage.

### **3.7 Image tags versus image digests**

This is extremely important for production DevOps.

Suppose you publish:

```
formpipe-api:latest
```

Tomorrow, the same tag may point to another image.

A tag is a human-readable reference, not a guarantee of immutable image content.

An image digest identifies the image content.

Example:

```
formpipe-api@sha256:abc123...
```

You should retain the digest of the exact image that passed validation.

### **3.8 Build once, promote the same image**

Consider:

```
Build image
    |
    v
Test image
    |
    v
Publish image
    |
    v
Use same digest in environments
```

Do not rebuild a different image for production and assume the previous testing evidence still applies.

**Key takeaway:** Approved dependencies, lockfiles, multi-stage Docker builds and immutable image digests improve software supply-chain reliability.

Official unit: [Build tested containers and manage dependency sources](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/3-build-tested-containers-manage-dependency-sources?utm_source=chatgpt.com).

## **4. Generate build pipelines and publish accepted outputs with Copilot**

This unit connects AI assistance with actual CI pipeline implementation.

### **4.1 What can Copilot generate?**

Copilot can help generate:

- Azure Pipelines YAML.
- GitHub Actions workflows.
- Dockerfiles.
- Dependency configuration.
- Build and test steps.
- Artifact publishing configuration.

However, generated pipeline YAML must be reviewed.

### **4.2 Example: Ask Copilot to create an Azure pipeline**

```
Analyze the existing Formpipe repository.

Create a proposed Azure Pipelines YAML
for the application build.

Requirements:

1. Use the existing repository structure.
2. Restore dependencies.
3. Compile the application.
4. Run automated tests.
5. Publish test results.
6. Create a versioned build artifact.
7. Do not deploy to any environment.
8. Do not publish Docker images yet.

Explain every stage and its purpose.

Identify permissions and security risks.

Do not modify production pipelines.
```

This is a build-only request.

You are asking Copilot to generate a pipeline proposal, not to deploy anything.

### **4.3 Understand build-only versus publication**

There are different levels of pipeline authority.

| Activity | Description |
| --- | --- |
| Build | Compile application. |
| Validate | Run tests and quality checks. |
| Package | Create ZIP or Docker image. |
| Publish | Upload accepted output to a registry or feed. |
| Deploy | Release output into an environment. |

A pipeline that can build an application should not automatically receive production publishing permissions.

### **4.4 Understand Azure Artifacts and GitHub Packages**

Suppose your team creates a reusable package.

You can publish it to an approved package feed.

Example:

```
Source repository
      |
      v
CI pipeline
      |
      v
Build package
      |
      v
Run tests
      |
      v
Publish package
      |
      v
Azure Artifacts
```

Another application can consume the package from the feed.

### **4.5 Understand versioning**

Two important versioning strategies:

**Semantic Versioning (SemVer)**

```
MAJOR.MINOR.PATCH

1.4.2
```

| Component | Meaning |
| --- | --- |
| MAJOR | Incompatible changes. |
| MINOR | New backward-compatible functionality. |
| PATCH | Backward-compatible bug fixes. |

**Calendar Versioning (CalVer)**

Versioning based on release dates.

Example:

```
2026.12.1
```

Choose a strategy that fits the package and release process.

### **4.6 Understand the publishing boundary**

Consider two separate jobs:

```
Validation job
      |
      v
Test results
      |
      v
Accepted artifact
      |
      v
Publication job
      |
      v
Approved registry
```

The validation job should not need privileged publishing credentials.

The publishing job should receive only the necessary permissions.

This separation reduces the risk of untrusted code publishing unauthorized packages.

### **4.7 What should you ask Copilot to review?**

```
Review this generated Azure Pipelines YAML.

Check:

1. Are the triggers correct?
2. Are build and test stages properly ordered?
3. Are test failures blocking publication?
4. Are dependencies pinned appropriately?
5. Are artifacts linked to the source commit?
6. Are secrets protected?
7. Does the pipeline have unnecessary permissions?
8. Is publication separated from validation?

Identify issues and suggest corrections.

Do not execute or publish anything.
```

### **4.8 Important engineering principle**

Copilot-generated pipeline code must not be trusted merely because it looks correct.

You must verify:

- YAML syntax.
- Task versions.
- Trigger behaviour.
- Job dependencies.
- Permissions.
- Test execution.
- Artifact identity.
- Publishing restrictions.

**Key takeaway:** Copilot can accelerate pipeline creation, but engineers remain responsible for verifying the pipeline's execution and security boundaries.

Official unit: [Generate build pipelines and publish accepted outputs with Copilot](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/4-generate-build-pipelines-publish-accepted-outputs-copilot?utm_source=chatgpt.com).

## **5. Govern build workers, runtime agents and remediation**

This unit is particularly relevant to your current self-hosted Azure DevOps agent work.

**What is Microsoft teaching here?**

The machines that execute pipelines are security boundaries.

A build agent is not simply a machine that runs YAML commands. It executes repository-controlled code and may have access to sensitive resources.

### **5.1 Understand build agents and runners**

| Platform | Execution worker |
| --- | --- |
| Azure Pipelines | Agent |
| GitHub Actions | Runner |

An agent or runner executes pipeline jobs.

Example:

```
Azure DevOps
     |
     v
Pipeline
     |
     v
Self-hosted agent
     |
     +---- Git checkout
     |
     +---- Terraform
     |
     +---- Docker
     |
     +---- Tests
```

### **5.2 Microsoft explains two execution models**

| Type | Description |
| --- | --- |
| Microsoft-hosted | Microsoft provides and manages the execution machine. |
| Self-hosted | Organization manages its own execution machine. |

### **5.3 Hosted versus self-hosted agents**

| Feature | Hosted | Self-hosted |
| --- | --- | --- |
| Infrastructure management | Microsoft | Your organization |
| Custom tools | Limited to available images and setup | More control |
| Private network access | Requires suitable connectivity | Can be configured |
| Maintenance | Less responsibility | Your responsibility |
| Persistent machine state | Generally fresh hosted environment | May persist between jobs |
| Cost | Depends on plan and usage | Infrastructure and maintenance costs |

### **5.4 What is an ephemeral agent?**

An ephemeral agent is a temporary worker that is discarded after its intended execution lifecycle.

Example:

```
Pipeline starts
      |
      v
Create temporary VM
      |
      v
Run build
      |
      v
Run tests
      |
      v
Collect artifacts
      |
      v
Destroy VM
```

Why is this useful?

A persistent self-hosted agent may retain:

- Temporary files.
- Cached dependencies.
- Processes.
- Credentials.
- Workspace data.

A properly isolated ephemeral worker reduces the possibility of one job affecting another.

### **5.5 Separate validation and publishing agents**

This is a key security concept.

Consider two agent pools:

```
                    Azure DevOps
                         |
             +-----------+-----------+
             |                       |
             v                       v
       Validation pool          Publisher pool
             |                       |
       Build and tests          Publish packages
       PR validation            Approved registry
       No production secrets    Limited publishing access
```

Why?

Pull-request code may come from an untrusted contributor.

If that code executes on a machine with production credentials, an attacker could potentially expose those credentials.

Therefore:

- Validation workers should have limited permissions.
- Publishing workers should be isolated.
- Production credentials should not be available to ordinary PR builds.
- Access to private networks should be restricted.

### **5.6 Containerization does not automatically provide security**

Running a build inside a Docker container does not automatically isolate the host machine.

A container can still have:

- Access to mounted host directories.
- Access to environment variables.
- Access to credentials.
- Network access.
- Access to Docker sockets.

You must design the actual security boundary.

### **5.7 What about remediation?**

Suppose a pipeline fails because of a dependency or configuration problem.

Copilot can:

1. Analyze the failure.
2. Identify the affected component.
3. Suggest a correction.
4. Explain possible side effects.
5. Generate a proposed fix.
6. Suggest validation steps.

But remediation must follow the approved change process.

Example prompt:

```
Analyze the failed Azure Pipeline.

Identify:
1. Failed stage and task.
2. Actual error message.
3. Root-cause candidates.
4. Related configuration files.
5. Minimal corrective action.
6. Tests required after the correction.

Do not modify the pipeline.
Do not restart production services.
Do not change agent permissions.
```

### **5.8 Pipeline performance and optimization**

Monitor:

| Metric | What it tells you |
| --- | --- |
| Queue time | How long jobs wait for workers. |
| Execution time | How long jobs take to run. |
| Failure rate | How frequently jobs fail. |
| First-attempt success | How often jobs pass without reruns. |
| Resource consumption | CPU, memory and worker usage. |
| Cache effectiveness | Whether dependency caching saves time. |

Do not optimize a pipeline simply by removing required tests.

**Key takeaway:** Build agents and runners must be isolated according to the work they execute and the credentials they require.

Official unit: [Govern build workers, runtime agents, and remediation](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/5-govern-build-workers-runtime-agents-remediation?utm_source=chatgpt.com).

## **6. Exercise: Build web and chat CI with GitHub Copilot**

60 minutesMicrosoft's exercise applies the concepts to web and chat application CI.

The purpose is to practice generating and validating build workflows with Copilot.

### **Expected learning process**

| Step | Activity |
| --- | --- |
| 1 | Understand the application repository. |
| 2 | Identify build requirements. |
| 3 | Generate CI pipeline proposals. |
| 4 | Configure dependencies. |
| 5 | Add build and test steps. |
| 6 | Validate Docker build configuration. |
| 7 | Configure artifacts. |
| 8 | Review publication permissions. |
| 9 | Execute and examine results. |
| 10 | Retain evidence of the accepted outputs. |

### **Sample practical prompt**

```
You are a DevOps engineer.

Analyze the web application and chat application
repositories.

Design separate CI pipelines.

Requirements:

1. Build both applications.
2. Run their automated tests.
3. Generate container images.
4. Identify required dependencies.
5. Scan the container images.
6. Record image digests.
7. Retain test and scan reports.
8. Separate validation and publication permissions.

Do not deploy the applications.

Provide the YAML and explain each stage.
```

**What should you understand?**

You should be able to explain why a pipeline has separate build, test, package and publish stages.

You should also be able to review Copilot-generated YAML rather than blindly accepting it.

## **7. Knowledge check**

**Module 2 self-assessment**

0/5 answered**1****. ****What is the main purpose of CI?**

Automatically validate source-code changesManage employee accessReplace Git

**2****. ****What does a pipeline artifact represent?**

A Git branchAn output retained from a pipeline runA service principal

**3****. ****Why is an image digest important?**

It identifies image contentIt changes Docker tags automaticallyIt provides Azure RBAC

**4****. ****Should a PR validation agent have production publishing credentials?**

Yes, alwaysNo, validation and publishing should be separatedOnly if it uses Docker

**5****. ****What is the purpose of a lockfile?**

Record resolved dependency versionsStore Azure passwordsControl branch permissions

Check my answers**Module 2 summary**

You should now understand:

1. CI pipeline architecture.
2. Push and PR triggers.
3. Azure Pipelines versus GitHub Actions.
4. Build, test and package stages.
5. Pipeline artifacts.
6. Docker multi-stage builds.
7. Dependency management and lockfiles.
8. Image tags and digests.
9. Azure Artifacts and GitHub Packages.
10. Copilot-generated YAML.
11. Build agents and runners.
12. Separation of validation and publishing.
13. Pipeline security and performance.

# **Final revision – Complete learning path at a glance**

## **1. Complete engineering workflow**

This is the most important concept to remember from the entire learning path.

1. **Plan the change**

Azure Boards – Define requirements, acceptance criteria and dependencies.
2. **Understand the repository**

Copilot – Analyze repository structure, relevant files and existing implementation.
3. **Create a feature branch**

Git – Isolate the changes from the main branch.
4. **Implement the change**

Copilot – Suggest code, configuration and tests.
5. **Create a pull request**

GitHub / Azure Repos – Submit changes for review.
6. **Review and approve**

Human reviewers – Validate requirements, security and correctness.
7. **Build and validate**

Azure Pipelines / GitHub Actions – Compile and execute tests.
8. **Package and identify**

Docker / Artifact tools – Create outputs and record their identity.
9. **Publish accepted outputs**

Azure Artifacts / Container Registry – Store approved outputs with scoped permissions.

## **2. Important concepts to remember**

| Concept | Remember this |
| --- | --- |
| GitHub Flow | Feature branch → PR → Review → Merge |
| Git Worktree | Multiple working directories for parallel tasks |
| STRIDE | Identify security threats |
| Change contract | Define exactly what must change and what must not change |
| GitHub MCP | Provides repository context to Copilot |
| Repository instructions | Guide Copilot's behaviour |
| Branch policies | Enforce contribution rules |
| CI | Automatically build and validate |
| Pipeline artifacts | Retain build outputs |
| Lockfile | Maintain consistent dependency resolution |
| Multi-stage Docker | Separate build and runtime environments |
| Image digest | Identify exact image content |
| Azure Artifacts | Manage packages and feeds |
| Self-hosted agent | Organization-managed pipeline worker |
| Ephemeral agent | Temporary execution worker |
| Least privilege | Give only required permissions |

## **3. How these concepts apply to your Formpipe DevOps project**

Let's translate the learning path into your actual project.

| Learning concept | Formpipe implementation |
| --- | --- |
| Repository context | `formpipe` repository |
| Repository instructions | `.github/agents/` and Copilot instructions |
| AI-assisted investigation | Analyze AKS, Terraform and Keycloak configurations |
| MCP integration | Azure DevOps MCP and approved GitHub MCP tools |
| Feature branches | Separate branches for infrastructure changes |
| Git Worktree | Isolate concurrent agent tasks |
| Pull requests | Review Terraform and configuration changes |
| Acceptance criteria | Define expected infrastructure behaviour |
| CI validation | Terraform formatting, validation and plan |
| Security checks | Trivy, Checkov and dependency scanning where applicable |
| Build agents | Self-hosted Azure DevOps agent pools |
| Artifact management | Retain pipeline outputs and validation reports |
| Governance | Separate read-only investigation from authorized changes |

### **Practical implementation example**

Suppose Mike assigns this work item:

**Work item:** Improve monitoring for AKS clusters.

Your future AI-assisted workflow could look like this:

```
Azure Boards
    |
    v
Monitoring Work Item
    |
    v
DevOps Agent
    |
    +---- Understand Formpipe repository
    |
    +---- Identify AKS monitoring configuration
    |
    +---- Read Grafana / Prometheus context
    |
    +---- Prepare implementation plan
    |
    v
Human reviews plan
    |
    v
Create feature branch
    |
    v
Implement approved changes
    |
    v
Create Pull Request
    |
    v
CI validation
    |
    v
Human approval
    |
    v
Merge
```

Notice something important: the agent does not immediately start modifying infrastructure.

It first understands the project, prepares a plan and waits for authorization.

This is the controlled agentic DevOps approach you are learning.

## **4. Recommended practical exercises**

Don't just finish the Microsoft Learn reading. Try these exercises in a test repository.

**Practical completion tracker**

0/10 completed**1****. ****Repository understanding**

Ask Copilot to explain repository folders, important files and dependencies.

**2****. ****Git workflow**

Create a feature branch, modify a file, commit and raise a PR.

**3****. ****Worktree**

Create two worktrees for two independent tasks.

**4****. ****Code review**

Ask Copilot to review a PR against acceptance criteria.

**5****. ****Conflict resolution**

Create a conflict between two branches and resolve it.

**6****. ****MCP integration**

Connect approved repository read tools and retrieve PR information.

**7****. ****CI pipeline**

Create an Azure Pipeline with build and test stages.

**8****. ****Docker**

Build a multi-stage Docker image.

**9****. ****Artifact management**

Publish a test artifact and retrieve it in another job.

**10****. ****Agent security**

Separate validation and publishing identities.

## **5. What you should be able to explain to your team**

After completing these two modules, you should be able to answer these questions:

1. Why should we create feature branches instead of directly modifying main?
2. How does Git Worktree help multiple AI agents work independently?
3. How does Copilot understand an unfamiliar repository?
4. What is the difference between repository instructions and branch policies?
5. Why is human approval important?
6. How do we validate a PR automatically?
7. What is the difference between Azure Pipelines and GitHub Actions?
8. Why should we build and test the same Docker image?
9. Why is an image digest more reliable than a mutable tag?
10. Why should validation agents not have production publishing credentials?

If you can explain these without memorizing definitions, you have understood the learning path.

## **6. Official Microsoft learning references**

These are the original resources, in the same sequence as the notes.

**Learning path**

- [AZ-401: Build and validate with governed AI assistance](https://learn.microsoft.com/en-us/training/paths/az-401-build-validate-governed-ai/?utm_source=chatgpt.com)

**Module 1**

- [Manage source control and code review with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/?utm_source=chatgpt.com)
- [Design repository, branch and PR workflow](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/2-design-source-control-branch-pr-workflow?utm_source=chatgpt.com)
- [Review PRs and resolve conflicts](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/3-review-pull-requests-resolve-conflicts-with-copilot?utm_source=chatgpt.com)
- [Define PR acceptance criteria](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/4-define-pull-request-acceptance-criteria-verification-evidence?utm_source=chatgpt.com)
- [Guide Copilot with context, tools and instructions](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/5-guide-copilot-repository-assistance-context-tools-instructions?utm_source=chatgpt.com)
- [Govern repository contribution and merge authority](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/6-govern-repository-contribution-merge-authority?utm_source=chatgpt.com)

**Module 2**

- [Build and validate pipelines, containers and artifacts](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/?utm_source=chatgpt.com)
- [Design CI pipelines and build verification](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/2-design-ci-pipelines-build-verification?utm_source=chatgpt.com)
- [Build tested containers and manage dependencies](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/3-build-tested-containers-manage-dependency-sources?utm_source=chatgpt.com)
- [Generate build pipelines and publish outputs](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/4-generate-build-pipelines-publish-accepted-outputs-copilot?utm_source=chatgpt.com)
- [Govern build workers and runtime agents](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/5-govern-build-workers-runtime-agents-remediation?utm_source=chatgpt.com)

## **My recommendation for your learning**

Do not rush to the next AZ-401 learning path immediately.

Spend time implementing these concepts in a small test repository first.

Your priority should be:

1. Understand Git, branches, PRs and merge conflicts independently.
2. Create a working Azure Pipeline with proper build and test validation.
3. Build a Docker image and understand image digests.
4. Use Copilot to generate YAML and critically review its output.
5. Implement a read-only repository investigation agent before allowing write operations.

**The engineering maturity you should target:** You should be able to take a work item, understand the repository, design the implementation, create a feature branch, validate changes and prepare a PR without depending on a senior engineer for every step.

That is the practical outcome of this learning path.
