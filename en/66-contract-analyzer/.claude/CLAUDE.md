# Contract Analyzer Harness

A contract analysis subagent-based harness.

## Structure

```
.claude/
├── agents/
│   ├── clause-analyst.md
│   ├── risk-assessor.md
│   ├── comparison-reviewer.md
│   ├── clause-drafter.md
│   └── contract-coordinator.md
├── skills/
│   ├── contract-analyzer/
│   │   └── SKILL.md              — Orchestrator
│   ├── clause-risk-database/
│   │   └── SKILL.md              — Clause risk DB (risk levels, standard clauses, amendment examples)
│   └── negotiation-playbook/
│       └── SKILL.md              — Negotiation playbook (BATNA, concession strategies, clause alternatives)
└── CLAUDE.md                     — This file
```

## Usage

Trigger the `/contract-analyzer` skill, or make a natural language request.
