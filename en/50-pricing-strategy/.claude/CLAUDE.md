# Pricing Strategy Harness

Develop a pricing strategy: subagents collaborate to produce cost analysis, competitive pricing, value-based pricing, and simulations.

## Structure

```
.claude/
├── agents/
│   ├── cost-analyst.md          — Cost analysis (direct/indirect costs, BEP, margin structure)
│   ├── competitive-analyst.md   — Competitive pricing analysis (market positioning, price benchmarking)
│   ├── value-assessor.md        — Value-based pricing (WTP, value drivers, segments)
│   ├── pricing-simulator.md     — Pricing simulation (scenarios, elasticity, P&L impact)
│   └── pricing-reviewer.md      — Cross-validation (cost ↔ competitive ↔ value ↔ simulation consistency)
├── skills/
│   ├── pricing-strategy/
│       └── SKILL.md             — Orchestrator (subagent coordination, workflow, error handling)
│   ├── psm-analyzer/
│   │   └── SKILL.md             — PSM analysis (Van Westendorp, optimal price, segments)
│   └── price-elasticity-calculator/
│       └── SKILL.md             — Price elasticity (PED/XED, optimal price, simulation)
└── CLAUDE.md                    — This file
```

## Usage

Trigger the `/pricing-strategy` skill or make a natural language request such as "Build me a pricing strategy."

## Deliverables

All deliverables are saved in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_cost_analysis.md` — Cost analysis report
- `02_competitive_pricing.md` — Competitive pricing analysis report
- `03_value_pricing.md` — Value-based pricing analysis report
- `04_pricing_simulation.md` — Pricing simulation report
- `05_review_report.md` — Review report
