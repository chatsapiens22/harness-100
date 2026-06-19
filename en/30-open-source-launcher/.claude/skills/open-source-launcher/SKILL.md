---
name: open-source-launcher
description: "A full launch pipeline where specialist subagents collaborate to prepare an open source project for release — covering code cleanup, documentation, license selection, and community building. Use this skill for the full scope of open source launches: 'prepare an open source release', 'open-source this project', 'get ready for a GitHub release', 'pick an open source license', 'write a README', 'create a CONTRIBUTING guide', 'design an open source community', 'prepare a release', 'set up CI/CD', 'pre-release checks', and similar requests. It also supports cases where you only need a README or only a license review. However, actually creating the repository, calling GitHub configuration APIs, and executing package registry deployment are out of scope for this skill."
---

# Open Source Launcher — Open Source Project Launch Pipeline

Specialist subagents collaborate to prepare an open source project — code cleanup → documentation → license → community — all in one pass.

## Execution Mode

**Subagents** — The main agent invokes the specialist subagents via the Task tool and coordinates them. Each subagent works in its own context window, returns results to the main agent, and all outputs are shared and cross-validated through `_workspace/` files.

> Note: Enabling Agent Teams (experimental, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) additionally lets subagents communicate directly and collaborate via a shared task list.

## Agent Lineup

| Agent | File | Role | Type |
|---------|------|------|------|
| code-organizer | `.claude/agents/code-organizer.md` | Restructuring, refactoring, code standards | general-purpose |
| doc-writer | `.claude/agents/doc-writer.md` | README, contributing guide, API docs | general-purpose |
| license-specialist | `.claude/agents/license-specialist.md` | License selection, compatibility, legal review | general-purpose |
| community-manager | `.claude/agents/community-manager.md` | Governance, CoC, issue templates, CI/CD | general-purpose |
| launch-reviewer | `.claude/agents/launch-reviewer.md` | Cross-validation, launch readiness, final checklist | general-purpose |

## Workflow

### Phase 1: Preparation (handled directly by the orchestrator)

1. Extract from the user input:
    - **Project code**: the code or repository to be open-sourced
    - **Project goal**: library / framework / tool / application
    - **Target users**: who will use this project
    - **License preference** (optional): commercial use allowed, copyleft preference, etc.
    - **Existing documentation** (optional): a README or docs already written
2. Create a `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them into `_workspace/` and skip the corresponding phase
5. **Decide the execution mode** based on the scope of the request

### Phase 2: Subagent Setup and Execution

| Order | Task | Owner | Dependency | Output |
|------|------|------|------|--------|
| 1 | Code cleanup | code-organizer | None | `_workspace/01_code_organization.md` |
| 2a | Documentation | doc-writer | Task 1 | `_workspace/02_documentation.md` |
| 2b | License review | license-specialist | Task 1 | `_workspace/03_license_review.md` |
| 3 | Community setup | community-manager | Tasks 1, 2a, 2b | `_workspace/04_community_setup.md` |
| 4 | Launch review | launch-reviewer | Tasks 1–3 | `_workspace/05_launch_report.md` |

Tasks 2a (documentation) and 2b (license) run **in parallel**.

**Communication flow between peer subagents:**
- organizer done → hand the project structure and API to doc-writer, the dependency list to license-specialist, and the build/test procedures to community-manager
- doc-writer done → ask community-manager to confirm consistency between CONTRIBUTING and the issue templates
- license done → hand the license section content to doc-writer, and CLA/DCO to community-manager
- community done → hand the full setup to reviewer
- reviewer cross-validates all outputs. When a 🔴 required fix is found, request the fix from the relevant agent → rework → re-validate (up to 2 times)

### Phase 3: Integration and Final Output

1. Review every file in `_workspace/` and `_workspace/generated_files/`
2. Confirm that all 🔴 required fixes from the review report have been applied
3. Report the final summary to the user:
    - Code cleanup — `01_code_organization.md`
    - Documentation package — `02_documentation.md`
    - License — `03_license_review.md`
    - Community — `04_community_setup.md`
    - Launch report — `05_launch_report.md`
    - Generated files — `generated_files/` (README, LICENSE, CONTRIBUTING, CI, etc.)

## Modes by Task Scope

| User request pattern | Execution mode | Agents engaged |
|----------------|----------|-------------|
| "Prepare the full open source launch" | **Full launch** | All 5 |
| "Write the README" | **Documentation mode** | doc-writer + reviewer |
| "Review the license" | **License mode** | license-specialist + reviewer |
| "Set up CI/CD" | **CI mode** | community-manager + reviewer |
| "Run pre-release checks" | **Review mode** | reviewer alone |

## Data Passing Protocol

| Strategy | Method | Purpose |
|------|------|------|
| File-based | `_workspace/` directory | Store and share primary outputs |
| Generated files | `_workspace/generated_files/` | Files to actually place in the project |
| Coordination-based | Via the main agent | Real-time delivery of key information, fix requests |

## Error Handling

| Error type | Strategy |
|----------|------|
| No code provided | Provide a generic open source project template and checklist |
| Project language unknown | Proceed with a generic setup (EditorConfig, gitignore) and note language-specific options alongside |
| License conflict | Propose an alternative package or a license change option |
| Agent failure | Retry once → if it still fails, proceed without that output and note the gap in the review report |
| 🔴 found in review | Request the fix from the relevant agent → rework → re-validate (up to 2 times) |

## Test Scenarios

### Normal flow
**Prompt**: "I want to open-source this Python CLI tool under the MIT license and publish it to PyPI."
**Expected result**:
- Code cleanup: pyproject.toml setup, structure standardization, secret scan, .gitignore
- Documentation: README (badges + Quick Start + API), CONTRIBUTING, CHANGELOG
- License: MIT selected, dependency compatibility check, LICENSE file generated
- Community: GitHub Actions CI, PyPI deployment workflow, issue/PR templates
- Review: consistency matrix across all items, final launch checklist

### Existing-files flow
**Prompt**: "The README already exists — just review the license and set up CI." + README attached
**Expected result**:
- Copy the existing README to `_workspace/generated_files/README.md`
- Merge license mode + CI mode: engage license + community + reviewer

### Error flow
**Prompt**: "Help me prepare an open source release, but the code isn't cleaned up yet."
**Expected result**:
- When code is absent, provide a generic open source checklist and template set
- Note that "detailed analysis is possible once code is provided"
- Pre-provide a generic project structure + documentation templates + a license comparison table

## Per-Agent Extension Skills

| Skill | Path | Agent it strengthens | Role |
|------|------|-----------------|------|
| license-compatibility-matrix | `.claude/skills/license-compatibility-matrix/SKILL.md` | license-specialist | License compatibility matrix, SPDX, dual licensing, conflict resolution |
| community-health-metrics | `.claude/skills/community-health-metrics/SKILL.md` | community-manager, doc-writer | CHAOSS metrics, GitHub setup, issue/PR templates, contributor onboarding |
