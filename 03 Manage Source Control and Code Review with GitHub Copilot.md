# **Learning Notes: Manage Source Control and Code Review with GitHub Copilot**

Microsoft AZ-401 | Advanced | DevOps Engineer

**Main objective:** Learn how to use Git, GitHub Copilot and repository policies to manage code changes safely, review pull requests, resolve conflicts and control merging.

This module follows a real DevOps development workflow:

**Work item → Repository → Branch → Code changes → Commit → Pull Request → Code Review → Tests → Merge**

Source: [Microsoft Learn – Manage source control and code review with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/?utm_source=chatgpt.com).

## **1. Design a repository, branch and pull-request workflow**

**What are we learning?**

How developers safely make changes without affecting the main production code.

Example: You need to update a Terraform module to create an Azure Storage Account.

1. Clone the repository to your local machine.
2. Create a feature branch from `main`.
3. Make Terraform changes.
4. Commit the changes with a meaningful message.
5. Push the feature branch.
6. Create a Pull Request (PR).
7. Review, validate and merge into `main`.

Example commands:

```
git clone <repository-url>
git checkout -b feature/storage-account
git add .
git commit -m "Add storage account module"
git push origin feature/storage-account
```

**Important concepts:**

- `main`: Stable branch.
- `feature/*`: New development.
- Pull Request: Request to review and merge changes.
- Worktree: Allows multiple working directories for different branches without repeatedly switching branches.

**DevOps takeaway:** Never directly push unreviewed changes to production branches.

## **2. Review Pull Requests and Resolve Conflicts with Copilot**

**What are we learning?**

How to handle conflicts when multiple developers modify the same code.

Example:

- Developer A modifies an AKS deployment YAML.
- Developer B modifies the same YAML to change resource limits.
- Both push their changes.
- Git identifies conflicting changes.

Commands:

```
git switch feature/aks-deployment
git fetch origin
git merge origin/main
```

Resolve conflicts manually, inspect the changes and run tests.

**How Copilot helps:**

- Explain why conflicts occurred.
- Compare both developers' changes.
- Suggest a compatible solution.
- Identify missing regression tests.
- Review the final changes.

Sample prompt:

```
Compare my feature branch with main.
Identify conflicting changes.
Suggest the smallest safe resolution.
Preserve the intent of both changes.
Identify required tests.
Do not commit, push or merge.
```

**Important:** A conflict-free merge doesn't mean the application works correctly. Always validate the combined changes.

Microsoft Learn## **3. Define PR Acceptance Criteria and Verification Evidence**

**What are we learning?**

Before accepting a PR, define what must be achieved and how we prove it works.

Example: Terraform change to create an Azure Storage Account.

Acceptance criteria:

1. Storage Account must be created in the correct resource group.
2. HTTPS traffic must be enforced.
3. Public access must be disabled.
4. Required tags must be applied.
5. Terraform validation must pass.

Copilot can help:

- Identify missing test cases.
- Review Terraform changes.
- Compare implementation against requirements.
- Identify unnecessary code changes.

**Important concept:**

A successful test doesn't automatically mean the requirement is satisfied.

For example, `terraform validate` passing doesn't prove that your storage account has the correct security configuration.

Also, evidence must belong to the exact commit being reviewed. If code changes after review, previous evidence may become outdated.

Microsoft Learn## **4. Guide Copilot Repository Assistance with Context, Tools and Instructions**

**What are we learning?**

How to give Copilot enough project information to generate useful and accurate results.

Copilot cannot automatically understand every project requirement just because it has repository access.

Give it:

- Repository name and relevant folders.
- Work item or requirement.
- Relevant Terraform/YAML files.
- Existing implementation.
- Test requirements.
- Coding standards and restrictions.

**Example repository instructions**

GitHub:

```
.github/copilot-instructions.md
```

Azure Repos:

```
.azuredevops/copilot-instructions.md
```

These files guide Copilot on how to work with the repository.

**GitHub MCP integration**

GitHub MCP allows Copilot to retrieve repository information, issues, PRs and other supported information.

Example prompt:

```
Read the specified repository and work item.
Identify relevant Terraform files.
Understand the existing implementation.
Suggest changes based on requirements.
Show missing information and assumptions.
Do not modify any files.
```

**Important: Identity and permissions**

| Identity | Purpose |
| --- | --- |
| User sign-in | Interactive developer operations |
| GitHub App | Team-owned automation |
| GITHUB_TOKEN | GitHub Actions workflow operations |
| PAT | Approved token-based integration |
| Azure Service Connection | Azure resource access |

Never assume GitHub authentication automatically provides Azure permissions.

**DevOps takeaway:** Give Copilot the right context and minimum required permissions, not unrestricted access.

Microsoft Learn## **5. Govern Repository Contribution and Merge Authority**

**What are we learning?**

Who is allowed to modify, review and merge code?

There are four responsibilities:

| Role | Responsibility |
| --- | --- |
| Developer | Write and submit code |
| Reviewer | Review code and tests |
| Repository Admin | Manage permissions and policies |
| Integrator | Complete approved PR |

**Repository protection**

In GitHub:

- Branch protection.
- Repository rulesets.
- Required reviewers.
- Required status checks.

In Azure DevOps:

- Branch policies.
- Required reviewers.
- Build validation.
- Linked work items.
- Comment resolution.

**Important security principle:**

Copilot reviewing code does not mean Copilot is authorized to approve or merge it.

Keep human approval and repository policies independent of AI-generated suggestions.

Microsoft Learn## **6. Practical Exercise**

Microsoft provides two practice options.

**Option 1: GitHub**

- Create a sample repository.
- Create an issue and feature branch.
- Modify code.
- Create a PR.
- Request Copilot code review.
- Correct the issues and request another review.
- Merge after verification.

Approximately 45 minutes

**Option 2: Azure Repos**

- Create a sample Azure DevOps project.
- Create an Azure Boards work item.
- Link it to a feature branch.
- Create a PR.
- Configure branch policies.
- Request Copilot review.
- Fix issues and complete the PR.

Approximately 45 minutes, excluding administrator setup

Source: [Microsoft practical exercise](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/7-exercise?utm_source=chatgpt.com)

## **7. Knowledge Check**

Complete the Microsoft knowledge check to verify your understanding.

[Open Knowledge Check](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/8-knowledge-check?utm_source=chatgpt.com)## **8. Module Summary – What You Should Remember**

| Concept | What you should understand |
| --- | --- |
| Git workflow | Clone → Branch → Commit → PR → Merge |
| Git worktree | Work on multiple branches independently |
| PR review | Review code before merging |
| Conflict resolution | Preserve both changes' intended behaviour |
| Acceptance criteria | Define expected results before coding |
| Copilot | Assist with code, tests and reviews |
| MCP | Provide repository context to Copilot |
| Identity | Use appropriate permissions for each operation |
| Branch policies | Enforce review and validation requirements |
| Governance | AI suggestions don't replace authorized approval |

Source: [Microsoft module summary](https://learn.microsoft.com/en-us/training/modules/manage-source-control-code-review-github-copilot/9-summary?utm_source=chatgpt.com).

## **9. Apply This Knowledge to Your DevOps Agent Project**

This is the most important part to understand before moving to implementation.

Imagine you assign your AI agent this task:

**Work item:** Update AKS deployment resource limits.

Your agent should follow this process:

1. **Understand the requirement**

Read the work item and acceptance criteria.
2. **Understand the repository**

Identify relevant Kubernetes YAML and Terraform files.
3. **Create a feature branch**

Work independently without changing `main`.
4. **Propose implementation**

Generate changes and explain the modifications.
5. **Validate**

Run approved tests and inspect the actual results.
6. **Create Pull Request**

Include work item, changes, risks and test evidence.
7. **Copilot code review**

Identify potential issues and address valid feedback.
8. **Human approval and merge**

Merge only when repository policies are satisfied.

**My recommendation:** Remember these three principles from this module:

1. **Context:** The agent must understand the work item and repository before modifying code.
2. **Verification:** Generated code and tests must be independently checked against requirements.
3. **Governance:** The agent can prepare and review changes, but repository permissions and approval policies control merging.

This module teaches you how to safely manage the source-code contribution lifecycle with AI. The next step in your AZ-401 learning is to understand how the accepted source code moves into CI pipelines, builds, artifacts and deployment.
