# Meeting Strategist Harness

meeting strategy document agenda itemstructuredesign→backgroundmaterialresearch→decision-makingframework→meetingrecordtemplate→ A harness where subagents collaborate to produce deliverables.

## structure

```
.claude/
├── agents/
│ ├── agenda-architect.md — agenda item design (meeting purpose, structure, time allocation)
│ ├── background-researcher.md — background research (related data, stakeholder analysis)
│ ├── framework-designer.md — decision-making framework (judgment standard, option assessment)
│ ├── template-builder.md — document template (meetingrecord, reporting )
│ └── followup-planner.md — and cross-verification (execution tracking, QA)
├── skills/
│ ├── meeting-strategist/
│ │ └── SKILL.md — Orchestrator (team , workflow, error handling)
│ ├── decision-frameworks/
│ │ └── SKILL.md — decision-making framework library (framework-designer extension)
│ └── facilitation-techniques/
│ └── SKILL.md — facilitation technique (agenda-architect extension)
└── CLAUDE.md — file
```

## usage

`/meeting-strategist` skill , "meeting preparation material create it" specialistannual request.

## deliverable

all deliverable `_workspace/` save:
- `00_input.md` — user input organization
- `01_agenda_design.md` — agenda item structure designfrom
- `02_background_brief.md` — background material 
- `03_decision_framework.md` — decision-making framework
- `04_meeting_templates.md` — meetingrecord and reporting template
- `05_followup_plan.md` — and verify report
