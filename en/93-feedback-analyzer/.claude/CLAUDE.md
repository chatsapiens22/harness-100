# Feedback Analyzer Harness

A customer/employee feedback analysis harness. subagents collaborate to handle everything from data collection through sentiment analysis, topic classification, trend detection, and insight reporting.

## Structure

```
.claude/
├── agents/
│   ├── data-collector.md       — Feedback data collection and cleansing
│   ├── sentiment-analyst.md    — Sentiment analysis (positive/negative/neutral, intensity)
│   ├── topic-classifier.md    — Topic classification (categories, keyword clustering)
│   ├── trend-detector.md      — Trend detection (time series, anomaly detection)
│   └── insight-writer.md      — Insight report (action items, prioritization)
├── skills/
│   ├── feedback-analyzer/
│   │   └── SKILL.md           — Orchestrator (subagent coordination, workflow, error handling)
│   ├── sentiment-scoring/
│   │   └── SKILL.md           — Sentiment analysis scoring (sentiment-analyst extension)
│   └── text-analytics-methods/
│       └── SKILL.md           — Text analytics methodology (topic-classifier extension)
└── CLAUDE.md                  — This file
```

## Usage

Trigger the `/feedback-analyzer` skill, or make a natural language request such as "Analyze customer feedback."

## Outputs

All outputs are saved to the `_workspace/` directory:
- `00_input.md` — Raw feedback data and analysis requirements
- `01_data_collection.md` — Data collection and cleansing results
- `02_sentiment_analysis.md` — Sentiment analysis results
- `03_topic_classification.md` — Topic classification results
- `04_trend_report.md` — Trend analysis results
- `05_insight_report.md` — Comprehensive insight report
