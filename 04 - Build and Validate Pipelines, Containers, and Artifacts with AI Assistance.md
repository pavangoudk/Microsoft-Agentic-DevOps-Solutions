# **Learning Notes: Build and Validate Pipelines, Containers, and Artifacts with AI Assistance**

Microsoft AZ-401 | Advanced | DevOps Engineer

**Main objective:** Learn how to convert accepted source code into tested build artifacts and container images using Azure Pipelines, GitHub Actions and GitHub Copilot.

Think of the workflow:

**Accepted Code → CI Pipeline → Build → Test → Docker Image → Artifact → Publish**

This module contains 8 units. 

Microsoft Learn

## **1. Design CI Pipelines and Build Verification**

**What are we learning?**

How to automatically build and test code whenever developers push changes or create PRs.

Example: A developer updates a Python application.

The CI pipeline should:

1. Trigger when code is pushed or a PR is created.
2. Checkout source code.
3. Install dependencies.
4. Build the application.
5. Run unit tests.
6. Generate test results.
7. Publish the build artifact.

**Important concepts:**

| Concept | Meaning |
| --- | --- |
| Trigger | When pipeline starts |
| Stage | Major pipeline phase |
| Job | Collection of tasks |
| Step | Individual command or action |
| Dependency | Defines execution order |
| Artifact | Output produced by a build |

Example Azure Pipeline:

```
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self

  - script: pip install -r requirements.txt
    displayName: Install dependencies

  - script: python -m pytest
    displayName: Run tests
```

**DevOps takeaway:** Build verification ensures bad code doesn't move forward unnoticed.

## **2. Build Tested Containers and Manage Dependency Sources**

**What are we learning?**

How to build secure and repeatable Docker images.

Example: You have a Python application that needs to run inside Kubernetes.

Basic Dockerfile:

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

Build the image:

```
docker build -t myapp:v1 .
```

Test the image:

```
docker run myapp:v1
```

**Important concepts:**

- **Base image:** Starting image used to build your container.
- **Dependency source:** Where packages and libraries are downloaded from.
- **Version pinning:** Specify exact dependency versions.
- **Image digest:** Unique content-based identifier of an image.
- **Dependency management:** Use trusted and approved package repositories.

Example:

```
myapp:v1
myapp@sha256:<image-digest>
```

Why use image digests?

Tags can point to different images over time. Digests identify a specific image version by its content.

**DevOps takeaway:** Don't blindly use `latest` in production. Pin dependencies and deploy verified image digests.

## **3. Generate Build Pipelines with GitHub Copilot**

**What are we learning?**

How Copilot can generate pipeline YAML based on your project requirements.

Example prompt:

```
Create an Azure Pipeline for my Python application.

Requirements:
- Use Ubuntu hosted agent.
- Install dependencies.
- Run unit tests.
- Build the Docker image.
- Publish the image as a pipeline artifact.
- Do not deploy to Azure.
- Do not use production credentials.

Explain every pipeline stage.
Identify missing information before generating YAML.
```

**What Copilot should understand:**

- Existing repository structure.
- Build commands and dependencies.
- Test locations.
- Pipeline triggers.
- Artifact output location.
- Security and permission requirements.

**Azure Pipelines vs GitHub Actions**

| Azure Pipelines | GitHub Actions |
| --- | --- |
| Stages | Jobs |
| Jobs | Jobs |
| Steps | Steps |
| `dependsOn` | `needs` |
| YAML templates | Reusable workflows |
| Pipeline artifacts | Workflow artifacts |

**Important:** Copilot-generated YAML is only a proposal. Review triggers, conditions, permissions, test execution and artifact paths before accepting it.

Microsoft Learn## **4. Govern Build Workers, Runtime Agents and Remediation**

**What are we learning?**

How to secure pipeline execution and allow AI to help troubleshoot build failures without giving it excessive permissions.

Example:

Your Docker image scan identifies a vulnerable package.

The correct process:

1. Identify the vulnerable package.
2. Check whether it comes from application dependencies or the base image.
3. Ask Copilot to suggest a fix.
4. Update the relevant dependency or base image.
5. Rebuild the container.
6. Run tests and security scans again.
7. Get approval before publishing.

**Important concepts:**

| Concept | Meaning |
| --- | --- |
| Hosted agent | Microsoft-managed build machine |
| Self-hosted agent | Your own managed build machine |
| Ephemeral agent | Temporary worker discarded after execution |
| Least privilege | Give agents only required permissions |
| Remediation | Fix identified vulnerabilities |
| SBOM | Software Bill of Materials; inventory of components |

**Critical security practice:**

**Validation worker**

Limited access- Build application
- Run tests
- Scan Docker images
- Generate reports

**Publication worker**

Privileged access
- Access approved registry
- Push verified images
- Publish approved packages

Never give an untrusted PR build access to production credentials or registry publishing permissions.

**DevOps takeaway:** Separate build and validation permissions from publishing permissions. AI can suggest fixes but cannot approve its own changes.

Microsoft Learn## **5. Practical Exercise**

Microsoft provides a hands-on exercise:

[Build web and chat CI with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/6-exercise?utm_source=chatgpt.com)

The objective is to practise generating and validating CI workflows with Copilot.

Focus on:

- Understanding repository requirements.
- Generating build workflows.
- Running automated checks.
- Validating build outputs.
- Reviewing Copilot suggestions.

## **6. Knowledge Check**

[Open Microsoft Knowledge Check](https://learn.microsoft.com/en-us/training/modules/build-validate-pipelines-containers-artifacts-ai-assistance/7-knowledge-check?utm_source=chatgpt.com)## **7. Module Summary – What You Should Remember**

| Concept | What you should understand |
| --- | --- |
| CI pipeline | Automatically builds and tests code |
| PR validation | Validates changes before merging |
| Build verification | Confirms expected behaviour |
| Docker multi-stage build | Separates build and runtime environments |
| Dependencies | Control package sources and versions |
| Image digest | Identifies exact container contents |
| Artifacts | Retain outputs from pipeline runs |
| Azure Artifacts | Stores and distributes packages |
| ACR | Stores Docker container images |
| GitHub Packages | Stores packages and container images |
| Copilot | Generates and reviews pipeline definitions |
| SBOM | Identifies software components |
| Least privilege | Restricts agent permissions |
| Remediation | Fixes vulnerabilities and validates again |

Microsoft Learn## **8. Apply This Knowledge to Your DevOps AI Agent**

Imagine you give your agent this work item:

**Work item:** Build and validate a Docker image for a Kubernetes application.

Your agent should follow this workflow:

1. **Understand source code**

Identify Dockerfile, dependencies and build commands.
2. **Understand pipeline**

Check existing YAML, triggers and reusable templates.
3. **Generate pipeline**

Prepare build, test and Docker image creation steps.
4. **Validate**

Run tests and scan the resulting image.
5. **Generate evidence**

Capture test reports, SBOM and image digest.
6. **Prepare publication**

Transfer the same verified image to an authorized publishing job.
7. **Human approval**

Review evidence and authorize publishing.

**Sample agent prompt:**

```
Analyze the existing CI pipeline.

Identify:
1. Build and test stages.
2. Docker image creation process.
3. Dependency sources.
4. Security scanning.
5. Artifact publishing.

Identify missing validations and security gaps.

Propose the minimum required changes.
Do not modify production pipelines or publish images.
```

## **Final takeaway**

Remember these four principles:

1. **Build once, verify properly:** Don't assume successful compilation means working software.
2. **Same artifact:** Test and publish the same identified output instead of rebuilding.
3. **Secure execution:** Separate validation agents from privileged publishing agents.
4. **AI governance:** Copilot proposes pipeline changes; engineering checks and permissions control execution.

**How this connects to your AZ-401 journey:**

- Previous module: How code gets reviewed and merged.
- This module: How accepted code becomes a tested artifact.
- Next step: How tested artifacts are deployed and promoted across environments.

The key distinction: **CI produces the verified artifact. CD takes that artifact and deploys it.**
