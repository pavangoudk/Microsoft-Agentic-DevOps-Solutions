# **AZ-401 Learning Notes: Manage Azure Boards by using GitHub Copilot integration**

Microsoft LearnIntermediate15 Units**Module objective:** Integrate Azure Boards with GitHub Copilot to manage work items, accelerate implementation, and maintain security, governance and end-to-end traceability.

These notes follow Microsoft's original module sequence, with simplified explanations and only the important learning points.

## **1. Introduction**

Modern DevOps teams use Azure Boards for planning and GitHub Copilot for AI-assisted development.

| Tool | Purpose |
| --- | --- |
| Azure Boards | Manage Epics, Features, Stories, Bugs and Tasks. |
| GitHub | Manage source code, commits and pull requests. |
| GitHub Copilot | Assist with coding, testing and implementation. |

**Why integration matters**

- Centralized work tracking.
- Better context for Copilot.
- Reduced manual status updates.
- Improved team collaboration.

**Key takeaway:** Azure Boards manages planning, GitHub manages code, and Copilot assists implementation.

## **2. Understand the integration between Azure Boards and GitHub Copilot**

### **Key points**

- **Single Source of Truth:** Azure Boards maintains the authoritative backlog and priorities.
- **Streamlined Workflow:** Developers access work-item context while coding.
- **Better Collaboration:** Connects planning requirements with implementation.


| Role | Responsibility |
| --- | --- |
| Product Owner | Prioritize work items. |
| Team Lead | Ensure backlog quality. |
| Developer | Manage Copilot-assisted implementation. |
| Reviewer | Validate code quality and security. |
| Project Manager | Track progress and outcomes. |

### **Expected outcomes**

- Faster delivery.
- Consistent implementation.
- Better visibility.
- Improved handoffs.

**Important:** Copilot does not replace engineering judgment. Human review is mandatory for quality, security and correctness.

## **3. Prepare environments, permissions, and prerequisites**

### **Prerequisites**

- Azure DevOps organization and project.
- GitHub account with repository access.
- Eligible GitHub Copilot subscription.
- Defined branching and review policies.

### **Access and permission checklist**

**Azure DevOps**

- View and edit work items.
- Manage project settings if configuring integration.
- Access Backlogs, Boards and Sprints.

**GitHub**

- Install or approve the Azure Boards app.
- Create branches and pull requests.
- View agent activity and review comments.

### **Environment quality gates**

- Work-item hierarchy: Epic → Feature → Story/Bug → Task.
- Sprint and iteration paths configured.
- Area paths and team ownership aligned.
- Test expectations documented in templates.

### **Common setup issues**

| Issue | Impact |
| --- | --- |
| Excessive permissions | Security risks |
| Unclear ownership | Delayed reviews |
| Incomplete work items | Poor AI output |
| Missing Definition of Done | Inconsistent completion decisions |

**Key takeaway:** Prepare access, permissions and project structure before delegating work to Copilot.

## **4. Connect Azure Boards to GitHub repositories**

### **Connection process**

1. Install and authorize the Azure Boards GitHub app.
2. Authenticate the GitHub connection from Azure DevOps.
3. Select the Azure DevOps organization and project.
4. Validate the connection in project settings.

### **Repository selection strategy**

- Start with one pilot repository and one team.
- Validate commit and pull-request linking.
- Expand repositories gradually.
- Reassess permissions when expanding scope.

### **Validate the connection**

Confirm that:

- Work items link to commits and pull requests.
- Development links appear in Azure Boards.
- Sprint and board views show development progress.

### **Troubleshooting**

- Check GitHub app repository authorization.
- Verify identity and permissions in both platforms.
- Confirm Copilot subscription eligibility.
- Ensure developers use the connected repository.
- Check that work-item references are included consistently.

**Important:** GitHub Copilot Free is not compatible with this integration.

**Key takeaway:** Start with a pilot repository, validate end-to-end linking, and expand gradually.

## **5. Analyze backlog items with GitHub Copilot Chat**

Before delegating tasks, use Copilot Chat to check whether work items are ready for AI-assisted implementation.

### **What to analyze first**

Good candidates have:

- Clear problem statements.
- Limited and identifiable code impact.
- Testable acceptance criteria.
- Minimal external dependencies or approvals.

Low-readiness items:

- Ambiguous requirements.
- Major architecture decisions.
- External credential dependencies.

### **Prompt patterns**

Ask Copilot to evaluate:

- Technical complexity and risk.
- Missing requirements.
- Dependencies requiring human action.
- Suggested task breakdown.

### **Expected outputs**

- Ranked list of delegation-ready work items.
- Missing information and requirement gaps.
- Recommended implementation sequence.
- Tasks that should remain human-led.

**Practical prompt:**

```
Analyze these Azure Boards work items.

Evaluate each item based on:
1. Requirement clarity
2. Technical complexity
3. Dependencies
4. Implementation risks
5. Acceptance criteria

Classify each as:
- Ready for Copilot
- Needs refinement
- Human-led

Explain your reasoning.
```

**Important:** Copilot analysis supports planning; validate its recommendations against architecture, deadlines and team requirements.

## **6. Refine work items for AI-assisted delegation**

Well-written work items help Copilot generate relevant and reviewable code.

### **Practical work-item template**

| Section | What to include |
| --- | --- |
| Problem | Issue or required capability and business impact. |
| Acceptance criteria | Expected behavior, edge cases and tests. |
| Technical context | Components, APIs, services and relevant files. |
| Nonfunctional constraints | Performance, security and design standards. |

### **Quality check before delegation**

- Task is small enough for one pull request.
- Dependencies are identified.
- Validation steps are included.
- Reviewer can determine pass/fail from written criteria.

**Key takeaway:** Clear requirements reduce AI assumptions, rework and review time.

## **7. Delegate a single work item with GitHub Copilot**

Single-item delegation is the recommended starting approach for teams new to this integration.

### **Delegation sequence**

1. Open a refined work item in Azure Boards.
2. Start Copilot-assisted pull request creation from the work-item integration action.
3. Select the connected GitHub repository and base branch.
4. Confirm task scope and start the working session.

### **Monitor execution**

**GitHub**

- Monitor pull request activity.
- Review agent updates.
- Check commits and changes.

**Azure Boards**

- Review discussion updates.
- Check linked development artifacts.

### **What good progress looks like**

- PR description matches the work item.
- Commits satisfy acceptance criteria.
- Discussion threads communicate progress.
- Tests and validation notes are included.

### **When to pause and reset**

Stop and clarify when:

- Scope expands beyond the requirement.
- Copilot repeatedly misunderstands the task.
- Test coverage is insufficient.
- Changes violate architecture standards.

**Key takeaway:** Start with one work item, monitor execution, and improve the process before scaling.

## **8. Steer and review Copilot-generated pull requests**

Copilot-generated pull requests require active human supervision (*human-in-the-loop*).

### **Real-time steering practices**

Provide focused instructions while Copilot is working:

- Follow existing UI and component patterns.
- Apply required ordering and filtering.
- Follow naming and documentation conventions.
- Add missing tests.

For major requirement changes, update the Azure Boards work item first.

### **Human review checklist**

Before merging, verify:

- All acceptance criteria are satisfied.
- Security and privacy requirements are maintained.
- Unit and integration tests are meaningful.
- No unrelated changes are included.

### **Review outcomes**

| Outcome | When to use |
| --- | --- |
| Approve | All requirements are met. |
| Request changes | Corrections are needed. |
| Close/restart | Scope or assumptions are no longer valid. |

**Key takeaway:** AI generates changes; humans validate and approve them.

## **9. Coordinate multiple work items with AI assistance**

Parallel delegation can increase productivity, but requires careful coordination.

### **Identify safe parallel candidates**

Good candidates:

- Modify different components or layers.
- Have independent acceptance criteria.
- Can be tested separately.

Avoid parallel delegation when tasks:

- Modify the same critical files.
- Share database migrations.
- Depend on tightly coupled business logic.

### **Coordination pattern**

1. Refine each work item with clear boundaries.
2. Delegate each item through a separate PR.
3. Track each PR in Azure Boards.
4. Use Copilot Chat to assess overlap risks.

### **Cross-PR validation**

Before merging, check:

- Do PRs modify shared configuration or files?
- Are there conflicting validation assumptions?
- Does merge order affect runtime behavior?
- Are rollback options clear?

**Key takeaway:** Parallel execution is a scaling technique, not the starting approach. When risks are unclear, reduce concurrency and merge one change at a time.

## **10. Maintain end-to-end traceability in Azure Boards**

Traceability means tracking a requirement from initial planning through implementation, review and release.


- Map each delegated work item to one primary PR where possible.
- Keep PR descriptions aligned with work-item scope.
- Record important decisions in work-item comments.

### **Reporting and visibility**

Clean traceability helps teams:

- Review sprint progress.
- Identify blocked work items.
- Audit delivery quality.
- Support sprint retrospectives.

### **Common anti-patterns**

- One large PR covering unrelated work items.
- Manual status updates without code links.
- Closing work items before review and testing.

**Key takeaway:** Every implementation should be traceable to its original requirement.

## **11. Apply governance and security for AI-assisted workflows**

AI-assisted development must improve productivity without weakening security or governance.

### **Governance baseline**

Establish controls in three layers:

| Layer | Controls |
| --- | --- |
| Access controls | Least-privilege permissions in Azure DevOps and GitHub. |
| Process controls | Required reviewers, branch protection and test checks. |
| Audit controls | Retain work-item and PR history. |

### **Security practices**

- Never include secrets, PATs or sensitive data in prompts.
- Keep identity, credential and infrastructure changes human-approved.
- Require security reviews for authentication and authorization changes.
- Enforce dependency and code scanning in PR pipelines.

### **Human-led activities**

Keep these activities under experienced engineering control:

- Major architecture decisions.
- Compliance-sensitive policy changes.
- Production hotfixes without adequate test confidence.

### **Governance scorecard**

Track these metrics monthly:

| Metric | Purpose |
| --- | --- |
| First-review pass rate | Measure PR quality. |
| Rework cycles | Identify repeated corrections. |
| Security issues | Track vulnerabilities introduced or prevented. |
| Lead time | Compare AI-assisted and normal delivery. |

**Key takeaway:** Use least privilege, mandatory reviews, security scanning and audit history to govern AI-assisted development.

## **12. Drive adoption and continuous improvement**

Successful adoption requires measurable improvements, not just enabling Copilot.

### **Pilot-to-scale approach**

1. Start with one team and a limited work-item type, such as bug fixes.
2. Standardize work-item templates and review checklists.
3. Expand to more repositories and teams after meeting quality benchmarks.

### **Metrics that matter**

Measure both productivity and quality:

- Cycle time from work-item start to merge.
- Review iterations per PR.
- Defect escape rate after release.
- Team satisfaction and collaboration.

### **Build team capability**

- Conduct workshops on writing Copilot-ready work items.
- Share prompt examples and anti-patterns.
- Review successful and failed delegations in retrospectives.
- Maintain reusable team documentation.

### **Continuous improvement loop**

At the end of each sprint:

1. Identify where Copilot improved delivery.
2. Identify where unclear requirements caused rework.
3. Update templates, policies and guidance.
4. Compare metrics in the next sprint.

**Key takeaway:** Start small, measure results and improve the process every sprint.

## **13. Exercise – AI-assisted work item management in Azure Boards**

45 minutes### **Exercise requirements**

- Active GitHub account.
- Paid GitHub Copilot subscription (Free is not compatible).
- Azure DevOps project access.
- Visual Studio Code environment.

### **Exercise activities**

- Work with realistic e-commerce project work items.
- Delegate tasks to Copilot coding agent.
- Use Copilot Chat for planning and analysis.
- Experience the workflow from work-item creation to merged code.

**Note:** The exercise focuses on Azure DevOps and GitHub integration, not actual application code. 

Microsoft Learn

## **14. Module assessment – Important questions**

**Q1. What improves Copilot-assisted execution quality?**

Correct answerAdding explicit acceptance criteria, technical context and test expectations to work items.

**Q2. What provides the strongest delivery traceability?**

Correct answerLink work items to commits and PRs, and maintain status visibility through merge activity.

**Q3. What is the correct human-in-the-loop practice?**

Correct answerRequire reviewer validation for scope, security and test quality before merging.

Source: [Microsoft Learn – Module assessment](https://learn.microsoft.com/en-us/training/modules/manage-azure-boards-using-github-copilot/14-knowledge-check?utm_source=chatgpt.com).

## **15. Summary**

By completing this module, you learn to:

- Connect Azure Boards with GitHub repositories.
- Prepare high-quality work items for Copilot.
- Delegate and supervise AI-assisted implementation.
- Review Copilot-generated pull requests.
- Coordinate multiple work items while reducing merge risks.
- Maintain traceability between requirements and code.
- Apply security and governance controls.
- Improve adoption through metrics and retrospectives.

Microsoft Learn# **Final revision – Complete module at a glance**

## **Azure Boards + GitHub Copilot workflow**

1. **Plan**

Azure Boards – Define Epics, Features, Stories, Bugs and Tasks.
2. **Connect**

Integrate Azure Boards with GitHub repositories.
3. **Analyze**

Use Copilot Chat to evaluate backlog readiness.
4. **Refine**

Add problem statements, acceptance criteria and technical constraints.
5. **Delegate**

Start with one work item and one PR.
6. **Implement**

Copilot analyzes requirements and generates code.
7. **Review**

Validate security, testing, scope and code quality.
8. **Track**

Maintain links between work items, commits and PRs.
9. **Govern and improve**

Apply security controls, measure outcomes and improve every sprint.

## **Microsoft's recommended engineering principles**

1. Start with one work item before parallel delegation.
2. Write clear acceptance criteria before asking Copilot to implement.
3. Use separate PRs for independent work items.
4. Never bypass human review.
5. Apply least-privilege access.
6. Keep infrastructure, identity and sensitive production changes under human control.
7. Maintain end-to-end traceability.
8. Measure quality as well as delivery speed.

## **Official Microsoft Learn references**

The complete [15-unit Microsoft Learn module](https://learn.microsoft.com/en-us/training/modules/manage-azure-boards-using-github-copilot/?utm_source=chatgpt.com) covers all these topics.

For deeper practical reference:

- [Azure Boards overview](https://learn.microsoft.com/en-us/azure/devops/boards/get-started/what-is-azure-boards?utm_source=chatgpt.com)
- [Azure Boards and GitHub integration](https://learn.microsoft.com/en-us/azure/devops/boards/github/?utm_source=chatgpt.com)
- [Link GitHub commits and PRs to work items](https://learn.microsoft.com/en-us/azure/devops/boards/github/link-to-from-github?utm_source=chatgpt.com)
- [GitHub Copilot documentation](https://docs.github.com/en/copilot?utm_source=chatgpt.com)

**My recommendation for your DevOps learning:** Pay particular attention to Units 5–12. They cover backlog analysis, AI delegation, PR supervision, traceability, security and adoption – the engineering practices needed to use AI agents responsibly in a real DevOps team.
