# Legal Research Harness

A legal research subagent-based harness.

## Structure

```
.claude/
├── agents/
│   ├── case-searcher.md
│   ├── legal-analyst.md
│   ├── strategy-advisor.md
│   └── opinion-writer.md
├── skills/
│   ├── legal-research/
│   │   └── SKILL.md              — Orchestrator
│   ├── case-analysis-framework/
│   │   └── SKILL.md              — Case analysis framework (IRAC methodology, precedent analysis, ratio decidendi extraction)
│   └── legal-writing-methodology/
│       └── SKILL.md              — Legal writing methodology (legal memo format, opinion structure, citation rules)
└── CLAUDE.md                     — This file
```

## Usage

Trigger the `/legal-research` skill, or make a natural language request.
