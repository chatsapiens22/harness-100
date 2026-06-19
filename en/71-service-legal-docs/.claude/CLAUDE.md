# Service Legal Docs Harness

A service terms and legal document drafting subagent-based harness.

## Structure

```
.claude/
├── agents/
│   ├── tos-specialist.md
│   ├── privacy-specialist.md
│   ├── consumer-analyst.md
│   └── consistency-reviewer.md
├── skills/
│   ├── service-legal-docs/
│   │   └── SKILL.md              — Orchestrator
│   ├── unfair-terms-detector/
│   │   └── SKILL.md              — Unfair terms detector (unfairness criteria, regulatory examples, amendment suggestions)
│   └── cross-document-linker/
│       └── SKILL.md              — Cross-document linker (term consistency, cross-reference mapping, version management)
└── CLAUDE.md                     — This file
```

## Usage

Trigger the `/service-legal-docs` skill, or make a natural language request.
