---
name: community-health-metrics
description: "Open source project community health metrics, GitHub project setup best practices, and a contributor experience optimization guide. Use this skill when operating an open source community: 'community health', 'GitHub setup', 'issue template', 'PR template', 'CONTRIBUTING', 'Code of Conduct', 'contributor experience', 'GitHub Actions CI', and similar. It strengthens the community design capabilities of community-manager and doc-writer. However, legal license analysis and code refactoring are out of scope for this skill."
---

# Community Health Metrics — Open Source Community Health Guide

A framework for measuring and improving the health of an open source project's community.

## Health Metrics Framework

### CHAOSS model core metrics

| Category | Metric | Measurement | Healthy threshold |
|---------|------|------|----------|
| **Activity** | Commit frequency | Weekly commit count | > 5/week |
| **Activity** | Issue resolution time | Median issue open → close | < 7 days |
| **Activity** | PR review time | Median PR submit → first review | < 48 hours |
| **Diversity** | New contributor ratio | Monthly first-time contributors | > 2/month |
| **Diversity** | Bus Factor | Minimum people contributing 80% of code | > 2 |
| **Inclusion** | Contributor retention | Re-contribution ratio (6 months) | > 30% |
| **Inclusion** | First PR merge time | First contribution → merge | < 1 week |

### GitHub project scorecard

```markdown
## Project health checklist

### Required files (Must-have)
- [ ] README.md (badges, Quick Start, installation, usage)
- [ ] LICENSE
- [ ] CONTRIBUTING.md
- [ ] CODE_OF_CONDUCT.md
- [ ] CHANGELOG.md

### GitHub configuration
- [ ] .github/ISSUE_TEMPLATE/ (bug, feature, question)
- [ ] .github/PULL_REQUEST_TEMPLATE.md
- [ ] .github/workflows/ (CI, release)
- [ ] .github/FUNDING.yml (optional)
- [ ] .github/SECURITY.md (vulnerability reporting procedure)

### Quality tools
- [ ] CI pipeline (test, lint, build)
- [ ] Code coverage badge
- [ ] Automated dependency updates (Dependabot/Renovate)
- [ ] Release automation (semantic-release)
```

## Issue Template

### Bug report

```yaml
# .github/ISSUE_TEMPLATE/bug_report.yml
name: Bug Report
description: Found a bug? Let us know.
labels: ["bug", "triage"]
body:
  - type: textarea
    id: description
    attributes:
      label: Bug description
      description: What went wrong?
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
      description: Tell us the steps to reproduce the bug.
      value: |
        1.
        2.
        3.
  - type: textarea
    id: expected
    attributes:
      label: Expected behavior
  - type: textarea
    id: actual
    attributes:
      label: Actual behavior
  - type: input
    id: version
    attributes:
      label: Version
  - type: dropdown
    id: os
    attributes:
      label: Operating system
      options: [macOS, Windows, Linux, Other]
```

## PR Template

```markdown
<!-- .github/PULL_REQUEST_TEMPLATE.md -->
## Changes
<!-- What did you change and why? -->

## Type of change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation improvement
- [ ] Refactoring
- [ ] Test addition

## Checklist
- [ ] I added/updated tests
- [ ] I updated the documentation
- [ ] I updated CHANGELOG.md
- [ ] Existing tests pass

## Related issues
Closes #
```

## CI/CD Setup Recommendation

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
        node-version: [18, 20, 22]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm ci
      - run: npm test
      - run: npm run lint
```

## Contributor Journey Optimization

```
Discovery → README → Install → Use → Report issue → First PR → Regular contributor

Optimize each stage:
1. Discovery: SEO, social media, conferences
2. README: project understandable within 30 seconds
3. Install: 3 steps or fewer, copy-paste-able
4. Use: examples that run immediately
5. Issue: lower the barrier with templates
6. First PR: "good first issue" label, mentoring
7. Regular contribution: recognition (CONTRIBUTORS.md), role assignment
```

## First-Contributor Onboarding

```markdown
## Contributing

### Development environment setup
# Step 1: Fork & clone
git clone https://github.com/YOUR_ID/project.git

# Step 2: Install dependencies
npm install

# Step 3: Run tests
npm test

### Finding a good first issue
Check issues labeled "good first issue".

### PR submission procedure
1. Create a branch: git checkout -b fix/issue-123
2. Confirm tests pass after your change
3. Follow the commit message convention (Conventional Commits)
4. Confirm CI passes after submitting the PR
```
