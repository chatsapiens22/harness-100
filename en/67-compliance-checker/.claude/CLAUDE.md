# Compliance Checker Harness

Regulatory compliance verification — subagents collaborate to perform law mapping, status audit, gap analysis, and remediation planning.

## Structure

```
.claude/
├── agents/
│   ├── law-mapper.md           — Law analyst (identifies applicable regulations, maps clauses, extracts obligations)
│   ├── status-auditor.md       — Status auditor (investigates organizational status, collects evidence, assesses compliance)
│   ├── gap-analyst.md          — Gap analyst (compares legal requirements vs. status, calculates risk, derives priorities)
│   └── remediation-planner.md  — Remediation planner (corrective actions, scheduling, monitoring framework)
├── skills/
│   ├── compliance-checker/
│   │   └── SKILL.md            — Orchestrator (subagent coordination, workflow, error handling)
│   ├── regulation-knowledge-base/
│   │   └── SKILL.md            — Industry-specific regulatory law DB (for law-mapper, gap-analyst)
│   └── audit-checklist-engine/
│       └── SKILL.md            — Audit checklist generation engine (for status-auditor)
└── CLAUDE.md                   — This file
```

## Usage

Trigger the `/compliance-checker` skill or make a request in natural language such as "check regulatory compliance."

## Deliverables

All deliverables are saved in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_law_mapping.md` — Law mapping report
- `02_status_audit.md` — Status audit report
- `03_gap_analysis.md` — Gap analysis report
- `04_remediation_plan.md` — Remediation plan
