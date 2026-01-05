---
marp: true
theme: default
paginate: true
---

# GitHub Migration

Moving from Azure DevOps to GitHub

---

## Agenda

1. Migration Overview
2. What is a GitHub Workflow?
3. Pull Requests & Flow
4. Workflows Per PR Type
5. Converted Projects
6. Self-Hosted Build Agents
7. Artifact Locations

---

## Migration Overview

### What We Had (Azure DevOps)
- Build pipelines defined in `azure-pipelines.yml`
- Agent pools (e.g., CI-1)
- Manual triggers configured in DevOps portal

### What We Converted To (GitHub)
- GitHub Actions workflows in `.github/workflows/`
- Self-hosted runners + GitHub-hosted runners
- Event-driven triggers (push, PR, manual)

---

## Key Differences

| Azure DevOps | GitHub Actions |
|--------------|----------------|
| `azure-pipelines.yml` | `.github/workflows/*.yml` |
| Agent pools | Runners (self-hosted or GitHub-hosted) |
| Tasks (`DotNetCoreCLI@2`) | Actions (`actions/setup-dotnet@v4`) |
| Pipeline variables | Environment variables & secrets |
| Artifacts | GitHub Packages, GHCR, file shares |

---

## What is a GitHub Workflow?

A **workflow** is an automated process defined in YAML that runs when triggered by an event.

```yaml
name: CI

on:
  push:
    branches: [master]
  pull_request:
    branches: [master]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: dotnet build
```

---

## Workflow Triggers

| Trigger | Description |
|---------|-------------|
| `push` | Code pushed to branch |
| `pull_request` | PR opened, updated, or merged |
| `workflow_dispatch` | Manual trigger from UI |
| `schedule` | Cron-based scheduling |

---

## Workflow Components

- **Jobs**: Independent units of work (can run in parallel)
- **Steps**: Sequential tasks within a job
- **Actions**: Reusable units (`actions/checkout@v4`)
- **Runners**: Machines that execute jobs
- **Services**: Containers for dependencies (Postgres, Redis)

---

## Trunk-Based Development

We use **trunk-based development** - a branching strategy where all developers work off a single branch (the "trunk").

### Key Principles:
- **Short-lived feature branches** (hours to days, not weeks)
- **Frequent merges** to master/main
- **No long-running branches** (no develop, release branches)
- **Small, incremental changes**
- **Always releasable trunk**

---

## Trunk-Based Development Flow

![Trunk-Based Development](./images/trunk-based-development.svg)

---

## What is a Pull Request?

A **Pull Request (PR)** is a request to merge changes from one branch into another.

### PR Components:
- **Source branch**: Your feature/fix branch
- **Target branch**: Usually `master` or `main`
- **Description**: What changed and why
- **Reviewers**: Team members who review the code
- **Checks**: Automated workflows that validate changes

---

## PR Flow

![PR Flow](./images/pr-flow.svg)

---

## Common Workflow Types

| Workflow | Purpose |
|----------|---------|
| `ci-on-push.yml` | Build & test on every PR |
| `FullBuild.yml` | Full release build on merge |
| `codeql.yml` | Security vulnerability scanning |
| `tests.yml` | Integration & E2E tests |
| `pr-templates.yml` | PR description automation |

---

## ci-on-push.yml

**Purpose:** Validate code on every PR before merge

- Builds all projects
- Runs unit tests
- Runs on self-hosted Windows runner
- Fast feedback for developers

**Triggers:** `pull_request`, `workflow_dispatch`

---

## FullBuild.yml

![FullBuild Pipeline](./images/fullbuild-pipeline.svg)

---

## codeql.yml

**Purpose:** Security vulnerability scanning by GitHub

- Analyzes C# code for security issues
- SQL injection, XSS, command injection, etc.
- Results appear in GitHub Security tab
- Runs weekly + on every PR

```yaml
- name: Initialize CodeQL
  uses: github/codeql-action/init@v3
  with:
    languages: csharp
```

---

## tests.yml

**Purpose:** Run integration and E2E tests

- Integration tests against real databases
- E2E tests with Docker containers (Testcontainers)
- Uses GitHub-hosted runners with services
- Matrix strategy for parallel test categories

```yaml
services:
  postgres:
    image: postgres:16-alpine
  localstack:
    image: localstack/localstack:latest
```

---

## Workflows That Run on PRs

### On Pull Request (validation)
| Workflow | Purpose |
|----------|---------|
| `ci-on-push.yml` | Build + Unit Tests |
| `tests.yml` | Integration & E2E Tests |
| `codeql.yml` | Security scanning |

### On Merge to Master (deployment)
| Workflow | Purpose |
|----------|---------|
| `FullBuild.yml` | Full release build |

---

## Converted Projects

| Project | Description |
|---------|-------------|
| AcuoCore | Core shared libraries |
| AcuoWeb | Core shared library |
| MonitorAgent | Monitoring agent |
| MonitorCore | Monitoring core libraries |
| MonitorNotificationEngine | Notification service |
| Vna-CLI | Command line tools |
| VnaAudit | Audit service |

---

## Converted Projects (continued)

| Project | Description |
|---------|-------------|
| VnaConnector | Connector service |
| VnaSearch | Search service |
| VnaServer | Server application |
| VnaSts | Security token service |
| VnaSystem | System services |
| VnaWatchdog | Watchdog service |
| VnaWeb | Web application |

---

## Self-Hosted Build Agents

### Why Self-Hosted?
- Access to internal network (TREX file shares)
- Pre-installed tools and SDKs
- Windows containers (not available on GitHub-hosted)
- Load testing from internal network

---

## Self-Hosted Runner Types

### Windows Runners
- Full builds requiring TREX access
- Docker builds for Windows containers
- Code signing with internal certificates

### Load Test Runners
- `load-test-1`, `load-test-2`, `load-test-3`
- Internal network access for testing against dev servers
- Can run distributed load tests

---

## Artifact Locations

![Artifact Locations](./images/artifact-locations.svg)

---

## Summary

- **Workflows** replace Azure Pipelines
- **PRs** trigger validation; **merges** trigger deployments
- **Self-hosted runners** for internal network access
- **Artifacts** stored in TREX, GHCR, and GitHub NuGet

---

## Questions?

