# 🚀 Git, GitHub & GitHub Actions

A practical learning repository focused on Version Control, GitHub Collaboration, and CI/CD Automation using GitHub Actions. This repository covers essential Git commands, repository management, branching strategies, workflow automation, and continuous integration practices.

## 📚 Topics Covered

### 1. Git – Version Control
- Git Installation & Configuration
- Repository Initialization
- Git Add, Commit & Status
- Branching & Merging
- Git Reset & Revert
- Git Rebase & Cherry-Pick
- Merge Conflict Resolution
- Git Stash & Log
- Remote Repository Management

### 2. GitHub – Code Collaboration
- Repository Creation & Management
- Push & Pull Operations
- Branch Management
- Pull Requests
- Code Reviews
- Issues & Discussions
- Forking & Cloning
- README Documentation
- GitHub Projects

### 3. GitHub Actions – CI/CD Automation
- Introduction to GitHub Actions
- Workflow Configuration
- YAML Syntax
- Events & Triggers
- Jobs & Steps
- Runners & Actions
- Environment Variables
- GitHub Secrets
- Automated Testing
- Build Automation
- Continuous Integration (CI)
- Continuous Deployment (CD)

## ⚙️ GitHub Actions Workflow Example

Create a workflow file:

`.github/workflows/nodejs.yml`

```yaml
name: Node.js CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm install

      - name: Run Tests
        run: npm test --if-present

      - name: Build Application
        run: npm run build --if-present
```

## 🔄 CI/CD Workflow

1. Developer writes code.
2. Changes are committed using Git.
3. Code is pushed to GitHub.
4. GitHub Actions automatically triggers the workflow.
5. Dependencies are installed.
6. Automated tests are executed.
7. Application build is generated.
8. Successful workflows can proceed to deployment.

## 🛠️ Technologies & Tools

- Git
- GitHub
- GitHub Actions
- YAML
- Node.js
- npm
- Docker
- VS Code
- Git Bash / PowerShell

## 🎯 Learning Objectives

- Understand version control fundamentals.
- Manage code using Git and GitHub.
- Collaborate through branches and pull requests.
- Automate testing and builds.
- Create CI/CD pipelines.
- Understand real-world development workflows.

## 💡 Why This Repository?

This repository serves as a practical guide for developers who want to improve their Git workflow, understand GitHub collaboration, and learn automation through GitHub Actions.

**Learn. Commit. Push. Automate. Deploy.** 🚀
