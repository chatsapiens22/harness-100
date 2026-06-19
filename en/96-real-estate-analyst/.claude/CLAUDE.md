# Real Estate Analyst Harness

A real estate analysis harness. subagents collaborate to produce market research, location analysis, profitability analysis, risk assessment, and investment reports.

## Structure

```
.claude/
├── agents/
│   ├── market-researcher.md      — Market research (macroeconomics, regional market, supply/demand)
│   ├── location-analyst.md       — Location analysis (transit, schools, commercial district, development potential)
│   ├── profitability-analyst.md  — Profitability analysis (rental yield, cash flow, IRR)
│   ├── risk-assessor.md          — Risk assessment (regulatory, market, liquidity risk)
│   └── report-writer.md          — Investment report (overall judgment, investment opinion)
├── skills/
│   ├── real-estate-analyst/
│   │   └── SKILL.md              — Orchestrator (subagent coordination, workflow, error handling)
│   ├── cap-rate-calculator/
│   │   └── SKILL.md              — Yield calculator (profitability-analyst extension)
│   └── location-scoring/
│       └── SKILL.md              — Location evaluation scorecard (location-analyst extension)
└── CLAUDE.md                     — This file
```

## Usage

Trigger the `/real-estate-analyst` skill, or make a natural language request such as "Analyze this real estate property."

## Outputs

All outputs are saved to the `_workspace/` directory:
- `00_input.md` — Analysis target and investment conditions
- `01_market_research.md` — Market research report
- `02_location_analysis.md` — Location analysis report
- `03_profitability_analysis.md` — Profitability analysis report
- `04_risk_assessment.md` — Risk assessment report
- `05_investment_report.md` — Comprehensive investment report
