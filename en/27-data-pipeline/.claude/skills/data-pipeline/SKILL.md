---
name: data-pipeline
description: "A full pipeline where specialist subagents collaborate to design and implement data pipeline ingestion, transformation, loading, quality verification, and monitoring. Use this skill for the whole spectrum of data pipeline design and construction — triggered by requests like 'design a data pipeline', 'build an ETL pipeline', 'automate data ingestion', 'data warehouse pipeline', 'design an ELT', 'batch pipeline', 'streaming pipeline', 'build an Airflow DAG', 'design a dbt model', 'data quality verification framework', and so on. It also supports cases where only the quality verification or monitoring of an existing pipeline is needed. However, directly running real-time streaming engines (Flink/Spark Streaming), provisioning cloud infrastructure, and database administrator (DBA) work are out of scope for this skill."
---

# Data Pipeline — data pipeline design & implementation

Specialist subagents collaborate to design and implement a data pipeline's ingestion → transformation → loading → quality verification → monitoring in one pass.

## Execution mode

**Subagents** — The main agent invokes the specialist subagents via the Task tool and coordinates them. Each subagent works in its own context window, returns results to the main agent, and all outputs are shared and cross-validated through `_workspace/` files.

> Note: Enabling Agent Teams (experimental, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) additionally lets subagents communicate directly and collaborate via a shared task list.

## Agent roster

| Subagent | File | Role | Type |
|---------|------|------|------|
| etl-architect | `.claude/agents/etl-architect.md` | source analysis, schema design, pipeline structure | general-purpose |
| data-quality-manager | `.claude/agents/data-quality-manager.md` | validation rules, profiling, anomaly detection | general-purpose |
| scheduler-engineer | `.claude/agents/scheduler-engineer.md` | DAG design, dependencies, retry strategy | general-purpose |
| monitoring-specialist | `.claude/agents/monitoring-specialist.md` | metrics, alerts, dashboards, SLA | general-purpose |
| pipeline-reviewer | `.claude/agents/pipeline-reviewer.md` | cross-validation, consistency, operational readiness | general-purpose |

## Workflow

### Phase 1: Preparation (the main agent does this directly)

1. Extract from the user's input:
    - **Data sources**: origin systems (DB, API, files, streaming)
    - **Target systems**: data warehouse, data lake, analytics platform
    - **Business requirements**: reporting cadence, SLA, data freshness
    - **Technical constraints** (optional): cloud vendor, existing stack, budget
    - **Existing files** (optional): schemas, queries, config files provided by the user
2. Create a `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them into `_workspace/` and skip the corresponding Phase
5. **Decide the execution mode** based on the scope of the request (see "Modes by work size" below)

### Phase 2: Subagent setup and execution

Set up the subagents and assign their tasks. The dependencies between tasks are as follows:

| Order | Task | Owner | Depends on | Output |
|------|------|------|------|--------|
| 1 | ETL architecture design | etl-architect | none | `_workspace/01_etl_architecture.md` |
| 2a | Data quality plan | data-quality-manager | Task 1 | `_workspace/02_data_quality_plan.md` |
| 2b | Scheduling configuration | scheduler-engineer | Task 1 | `_workspace/03_scheduler_config.md` |
| 3 | Monitoring configuration | monitoring-specialist | Tasks 1, 2a, 2b | `_workspace/04_monitoring_setup.md` |
| 4 | Pipeline review | pipeline-reviewer | Tasks 1, 2a, 2b, 3 | `_workspace/05_review_report.md` |

Run Tasks 2a (quality) and 2b (scheduling) **in parallel**. Both depend only on Task 1 (architecture), so they can start at the same time.

**Communication flow between peer subagents:**
- etl-architect done → hands the schema and business rules to quality-manager, the dependencies and resource requirements to scheduler, and the core metrics to monitoring
- quality-manager done → hands the validation-task insertion points and abort conditions to scheduler, and the quality metrics and SLA to monitoring
- scheduler done → hands the DAG execution metrics to monitoring
- reviewer cross-validates all outputs. On finding a 🔴 required fix, it requests a fix from the corresponding subagent → rework → re-verification (up to 2 rounds)

### Phase 3: Integration and final deliverables

Based on the reviewer's report, assemble the final deliverables:

1. Confirm all files in `_workspace/`
2. Confirm that all 🔴 required fixes in the review report have been applied
3. Report the final summary to the user:
    - ETL architecture — `01_etl_architecture.md`
    - Quality management plan — `02_data_quality_plan.md`
    - Scheduling configuration — `03_scheduler_config.md`
    - Monitoring configuration — `04_monitoring_setup.md`
    - Review report — `05_review_report.md`
    - Pipeline code — `pipeline_code/`

## Modes by work size

Adjust the agents involved based on the scope of the user's request:

| User request pattern | Execution mode | Agents involved |
|----------------|----------|-------------|
| "design a data pipeline", "build the full ETL" | **Full pipeline** | all 5 |
| "build a data quality verification framework" | **Quality mode** | etl-architect + quality-manager + reviewer |
| "design an Airflow DAG" | **Schedule mode** | etl-architect + scheduler + reviewer |
| "set up pipeline monitoring dashboards" | **Monitoring mode** | monitoring + reviewer |
| "review this pipeline" | **Review mode** | reviewer alone |

**Reusing existing files**: If the user provides existing files such as schemas or DAG code, copy them into the appropriate place under `_workspace/` and skip the agent for that stage.

## Data-passing protocol

| Strategy | Method | Use |
|------|------|------|
| File-based | `_workspace/` directory | Store and share primary deliverables |
| Coordination-based | Via the main agent | Pass real-time core information, request fixes |
| Progress tracking | Main agent (TodoWrite) | Track progress, manage dependencies |

File naming convention: `{order}_{agent}_{deliverable}.{extension}`

## Error handling

| Error type | Strategy |
|----------|------|
| Source connection info missing | Architect proceeds with a placeholder-based template, and the deliverable notes "connection info not provided" |
| Tech stack unknown | List options for the three major clouds (AWS/GCP/Azure) side by side and prompt the user to choose |
| Volume info missing | Present a 3-tier architecture: small (10K/day) · medium (1M/day) · large (100M/day) |
| Subagent failure | Retry once → on continued failure, proceed without that deliverable and note the omission in the review report |
| 🔴 found in review | Request a fix from the corresponding subagent → rework → re-verification (up to 2 rounds) |

## Test scenarios

### Normal flow
**Prompt**: "Design a daily batch pipeline that loads PostgreSQL order data into a BigQuery data warehouse. Base it on Airflow."
**Expected result**:
- ETL architecture: PostgreSQL CDC/incremental load strategy, Raw→Staging→Curated→Analytics 4-layer
- Quality plan: P0/P1/P2 validation rules based on order data characteristics, revenue aggregation cross-check
- Scheduling: Airflow DAG code (extract→stage→curate→analytics→quality_check), retry policy
- Monitoring: daily load count, latency, quality score dashboard
- Review: full-item consistency matrix

### Existing-file flow
**Prompt**: "Design data quality verification and monitoring for these dbt model files" + dbt model files attached
**Expected result**:
- Existing dbt models copied into `_workspace/`
- Quality mode + monitoring mode merged: quality-manager + monitoring + reviewer involved
- etl-architect and scheduler skipped

### Error flow
**Prompt**: "Design a data pipeline quickly — there are several sources but I don't know exactly which yet"
**Expected result**:
- Architect proceeds with a generic multi-source pipeline template
- Per-source connector placeholders included, 3-tier options by volume presented
- Review report notes "source info undetermined — redesign needed after confirmation"


## Per-agent extension skills

| Skill | Path | Agent enhanced | Role |
|------|------|-----------------|------|
| data-quality-framework | `.claude/skills/data-quality-framework/SKILL.md` | data-quality-manager | quality 6 dimensions, Great Expectations, dbt tests, data contracts |
| dag-orchestration-patterns | `.claude/skills/dag-orchestration-patterns/SKILL.md` | scheduler-engineer | Airflow DAG patterns, idempotency, retries, backfill, dependencies |
