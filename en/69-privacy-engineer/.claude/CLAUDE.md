# Privacy Engineer Harness

A privacy engineering subagent-based harness.

## Structure

```
.claude/
├── agents/
│   ├── privacy-law-analyst.md
│   ├── pia-assessor.md
│   ├── process-architect.md
│   └── consent-designer.md
├── skills/
│   ├── privacy-engineer/
│   │   └── SKILL.md              — Orchestrator
│   ├── gdpr-pipa-cross-reference/
│   │   └── SKILL.md              — GDPR-PIPA cross-reference (article mapping, requirements comparison, implementation guide)
│   └── data-flow-mapper/
│       └── SKILL.md              — Data flow mapper (data inventory, transfer mapping, legal basis matrix)
└── CLAUDE.md                     — This file
```

## Usage

Trigger the `/privacy-engineer` skill, or make a natural language request.
