---
name: security-audit
description: "Full security-audit pipeline in which specialist subagents collaborate to perform vulnerability scanning, code security analysis, penetration-test scenario writing, and remediation recommendations. Use this skill for security audits in general — 'run a security audit', 'check for vulnerabilities', 'security assessment', 'code security analysis', 'penetration test report', 'security vulnerability scan', 'OWASP review', 'secure coding review', 'security remediation plan', 'infrastructure security check'. It also supports cases where only code analysis or only remediation recommendations are needed. However, actual network penetration execution, malware analysis, SOC operations, and real-time security monitoring are out of scope for this skill."
---

# Security Audit — Full Security-Audit Pipeline

Specialist subagents collaborate to perform the security audit's vulnerability scan → code analysis → penetration-test report → remediation recommendations in a single pass.

## Execution Mode

**Subagents** — The main agent invokes the specialist subagents via the Task tool and coordinates them. Each subagent works in its own context window, returns results to the main agent, and all outputs are shared and cross-validated through `_workspace/` files.

> Note: Enabling Agent Teams (experimental, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) additionally lets subagents communicate directly and collaborate via a shared task list.

## Agent Composition

| Agent | File | Role | Type |
|---------|------|------|------|
| vulnerability-scanner | `.claude/agents/vulnerability-scanner.md` | CVE, dependency, and misconfiguration scanning | general-purpose |
| code-analyst | `.claude/agents/code-analyst.md` | SAST, secure coding, pattern detection | general-purpose |
| pentest-reporter | `.claude/agents/pentest-reporter.md` | Attack scenarios, PoC, impact analysis | general-purpose |
| security-consultant | `.claude/agents/security-consultant.md` | Remediation recommendations, roadmap, framework mapping | general-purpose |
| audit-reviewer | `.claude/agents/audit-reviewer.md` | Cross-validation, risk-rating adjustment, final report | general-purpose |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from the user's input:
    - **Audit target**: code repository, infrastructure, application URL
    - **Audit scope**: full/partial, included/excluded items
    - **Tech stack**: language, framework, cloud, DB
    - **Regulatory requirements** (optional): GDPR, Personal Information Protection Act, electronic finance supervision regulations
    - **Existing reports** (optional): prior audit reports, vulnerability lists
2. Create a `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If audit-target code is provided, finalize the analysis scope
5. If files already exist, copy them into `_workspace/` and skip the corresponding Phase
6. **Decide the execution mode** based on the requested scope

### Phase 2: Subagent Setup and Execution

Set up the subagents and assign tasks. The task dependencies are as follows:

| Order | Task | Owner | Depends on | Output |
|------|------|------|------|--------|
| 1a | Vulnerability scan | scanner | none | `_workspace/01_vulnerability_scan.md` |
| 1b | Code security analysis | analyst | none | `_workspace/02_code_analysis.md` |
| 2 | Penetration-test report | pentest | tasks 1a, 1b | `_workspace/03_pentest_report.md` |
| 3 | Remediation recommendations | consultant | tasks 1a, 1b, 2 | `_workspace/04_remediation_plan.md` |
| 4 | Audit review | reviewer | tasks 1a, 1b, 2, 3 | `_workspace/05_audit_report.md` |

Run task 1a (scan) and task 1b (code analysis) **in parallel**. Both have no initial dependencies, so they can start simultaneously.

**Communication flow between peer subagents:**
- scanner done → pass CWE mapping to analyst, pass exploitable vulnerabilities to pentest
- analyst done → pass data flows and attack vectors to pentest
- pentest done → pass business impact and urgency to consultant
- consultant done → pass the overall remediation plan to reviewer
- reviewer cross-validates all outputs. When a 🔴 must-fix is found, request a fix from the responsible agent → rework → re-validate (up to 2 times)

### Phase 3: Integration and Final Deliverables

Based on the reviewer's report, assemble the final deliverables:

1. Check all files in `_workspace/`
2. Confirm that all 🔴 must-fixes from the review report have been addressed
3. Report the final summary to the user:
    - Vulnerability scan — `01_vulnerability_scan.md`
    - Code analysis — `02_code_analysis.md`
    - Penetration test — `03_pentest_report.md`
    - Remediation recommendations — `04_remediation_plan.md`
    - Final audit report — `05_audit_report.md`

## Modes by Task Scope

| User request pattern | Execution mode | Agents deployed |
|----------------|----------|-------------|
| "Run a full security audit" | **Full audit** | All 5 |
| "Analyze this code for security" | **Code analysis mode** | analyst + reviewer |
| "Scan for vulnerabilities" | **Scan mode** | scanner + reviewer |
| "Build a remediation plan" (existing report) | **Consulting mode** | consultant + reviewer |
| "Review this security report" | **Review mode** | reviewer alone |

## Data-Passing Protocol

| Strategy | Method | Purpose |
|------|------|------|
| File-based | `_workspace/` directory | Store and share primary deliverables |
| Coordination-based | via the main agent | Real-time relay of core information, fix requests |
| Progress tracking | main agent (TodoWrite) | Track progress, manage dependencies |

Filename convention: `{order}_{agent}_{output}.{extension}`

## Error Handling

| Error type | Strategy |
|----------|------|
| No code provided | Ask the user for the code path; provide a general security checklist up front |
| CVE DB unreachable | Analyze from local knowledge, label as "offline scan" |
| Unknown tech stack | Attempt auto-detection from file extensions / import statements |
| Agent failure | Retry once → on failure proceed without that output and note the gap in the review report |
| 🔴 found in review | Request a fix from the responsible agent → rework → re-validate (up to 2 times) |

## Test Scenarios

### Normal flow
**Prompt**: "Run a full security audit on this Node.js Express web app codebase"
**Expected result**:
- Scan: npm dependency CVE list, secret detection, configuration review
- Code analysis: OWASP Top 10 vulnerabilities (XSS, SQL Injection, CSRF, etc.), with fix code included
- Penetration test: 3–5 attack scenarios, MITRE ATT&CK mapping, PoC procedures
- Remediation: NIST CSF gap analysis, short/medium/long-term roadmap
- Review: every item of the consistency matrix confirmed

### Existing-file flow
**Prompt**: "Based on the previous audit report, check remediation progress and add recommendations" + previous report attached
**Expected result**:
- Copy the previous report into `_workspace/`
- Consulting mode: deploy consultant + reviewer
- Track whether prior vulnerabilities were resolved + new recommendations

### Error flow
**Prompt**: "Run a security check; I'll give you the code later"
**Expected result**:
- When no code is provided, deliver a general security-audit checklist and framework mapping up front
- State that "detailed analysis is possible once the code is provided"
- Guide on infrastructure/configuration-level review items


## Per-Agent Extension Skills

| Skill | Path | Agent strengthened | Role |
|------|------|-----------------|------|
| owasp-testing-guide | `.claude/skills/owasp-testing-guide/SKILL.md` | code-analyst, pentest-reporter | Test methods and fix guidance per OWASP Top 10 vulnerability |
| cve-analysis | `.claude/skills/cve-analysis/SKILL.md` | vulnerability-scanner | CVSS score interpretation, dependency-scan tools, secret detection |
| threat-modeling | `.claude/skills/threat-modeling/SKILL.md` | security-consultant, pentest-reporter | STRIDE, DREAD, Attack Tree, attack-surface analysis |
