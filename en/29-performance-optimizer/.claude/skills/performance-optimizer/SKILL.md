---
name: performance-optimizer
description: "Full pipeline where specialist subagents collaborate to optimize application performance — profiling, bottleneck analysis, optimization implementation, and benchmark verification. Use this skill for all performance improvement work such as 'optimize performance', 'improve a slow API', 'optimize a query', 'reduce response time', 'performance profiling', 'bottleneck analysis', 'benchmark test', 'improve loading speed', 'reduce P95 response time', 'increase throughput'. It also supports cases where only a specific query optimization or profiling is needed. However, directly executing infrastructure provisioning, configuring load balancers, and directly deploying a CDN are out of scope for this skill."
---

# Performance Optimizer — full performance optimization pipeline

Specialist subagents collaborate to run profiling → bottleneck analysis → optimization → benchmarking for an application in a single pass.

## Execution mode

**Subagents** — The main agent invokes the specialist subagents via the Task tool and coordinates them. Each subagent works in its own context window, returns results to the main agent, and all outputs are shared and cross-validated through `_workspace/` files.

> Note: Enabling Agent Teams (experimental, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) additionally lets subagents communicate directly and collaborate via a shared task list.

## Agent configuration

| Agent | File | Role | Type |
|---------|------|------|------|
| profiler | `.claude/agents/profiler.md` | CPU, memory, I/O, network profiling | general-purpose |
| bottleneck-analyst | `.claude/agents/bottleneck-analyst.md` | Hotspot identification, root cause, impact assessment | general-purpose |
| optimization-engineer | `.claude/agents/optimization-engineer.md` | Code/query/architecture optimization | general-purpose |
| benchmark-manager | `.claude/agents/benchmark-manager.md` | Test design, execution, comparative analysis | general-purpose |
| perf-reviewer | `.claude/agents/perf-reviewer.md` | Cross-validation, regression prevention, final report | general-purpose |

## Workflow

### Phase 1: Preparation (handled directly by the orchestrator)

1. Extract from the user input:
    - **Optimization target**: code, API, query, the whole system
    - **Performance goal**: concrete numbers such as response time, throughput, memory usage
    - **Tech stack**: language, framework, DB, infrastructure
    - **Current problem** (optional): concrete symptoms, error logs, user complaints
    - **Existing files** (optional): profiling results, execution plans, code
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them into `_workspace/` and skip the corresponding Phase
5. **Decide the execution mode** based on the scope of the request

### Phase 2: Subagent configuration and execution

| Order | Task | Owner | Depends on | Output |
|------|------|------|------|--------|
| 1 | Profiling | profiler | none | `_workspace/01_profiling_report.md` |
| 2 | Bottleneck analysis | bottleneck-analyst | task 1 | `_workspace/02_bottleneck_analysis.md` |
| 3 | Optimization implementation | optimization-engineer | task 2 | `_workspace/03_optimization_plan.md` |
| 4 | Benchmark verification | benchmark-manager | tasks 1, 3 | `_workspace/04_benchmark_results.md` |
| 5 | Performance review | perf-reviewer | tasks 1–4 | `_workspace/05_review_report.md` |

**Communication flow between peer subagents:**
- profiler done → hand hotspots and resource-usage patterns to the analyst, hand baseline numbers to benchmark
- analyst done → hand the bottleneck priorities and root causes to the engineer, hand the performance budget to benchmark
- engineer done → hand the optimized code and expected numbers to benchmark
- benchmark done → hand the comparative analysis results to the reviewer
- The reviewer cross-validates all outputs. When a 🔴 required fix is found, it requests a fix from the responsible agent → rework → re-verification (up to 2 times)

### Phase 3: Integration and final output

1. Confirm all files in `_workspace/`
2. Confirm that all 🔴 required fixes from the review report have been applied
3. Report the final summary to the user:
    - Profiling — `01_profiling_report.md`
    - Bottleneck analysis — `02_bottleneck_analysis.md`
    - Optimization plan — `03_optimization_plan.md`
    - Benchmark — `04_benchmark_results.md`
    - Review report — `05_review_report.md`

## Modes by task size

| User request pattern | Execution mode | Agents involved |
|----------------|----------|-------------|
| "Optimize overall performance" | **Full pipeline** | all 5 |
| "Profile this code" | **Profiling mode** | profiler + reviewer |
| "Optimize this query" | **Query optimization mode** | profiler + analyst + engineer + reviewer |
| "Design a benchmark test" | **Benchmark mode** | benchmark + reviewer |
| "Verify this optimization result" | **Review mode** | reviewer alone |

## Data passing protocol

| Strategy | Method | Use |
|------|------|------|
| File-based | `_workspace/` directory | Storing and sharing the main outputs |
| Coordination-based | Via the main agent | Real-time delivery of core information, fix requests |
| Progress tracking | Main agent (TodoWrite) | Tracking progress status, managing dependencies |

## Error handling

| Error type | Strategy |
|----------|------|
| Profiling tool cannot be run | Fall back to static code analysis, provide a tool setup guide |
| No execution environment | Provide a benchmark script + execution guide, simulate expected results |
| Performance goal undefined | Propose goals based on industry standards (P95 < 200ms, error rate < 1%) |
| Agent failure | Retry once → on failure proceed without that output and note the gap in the review report |
| 🔴 found in review | Request a fix from the responsible agent → rework → re-verification (up to 2 times) |

## Test scenarios

### Normal flow
**Prompt**: "The response time of my Django REST API is 2 seconds at P95, and I want to reduce it below 500ms. Analyze the code and optimize it."
**Expected result**:
- Profiling: analyze Django middleware, ORM queries, and the serialization process; detect N+1 queries
- Bottleneck analysis: DB queries account for 70% of total response time → diagnose ORM N+1 + missing indexes
- Optimization: apply select_related/prefetch_related, add indexes, cache the queryset
- Benchmark: compare before/after with a k6 script, verify P95 2s → 400ms
- Review: confirm consistency, assess regression risk

### Flow using existing files
**Prompt**: "Analyze this profiling result and propose an optimization plan" + flame graph attached
**Expected result**:
- Use the existing profiling data as `_workspace/01_profiling_report.md`
- Skip profiler and bring in analyst + engineer + benchmark + reviewer

### Error flow
**Prompt**: "The site is slow but I don't know what the problem is"
**Expected result**:
- Perform static-code-analysis-based profiling
- Apply a checklist of common performance anti-patterns
- Note "applying a detailed profiling tool is recommended"


## Per-agent extension skills

| Skill | Path | Agents it strengthens | Role |
|------|------|-----------------|------|
| query-optimization-patterns | `.claude/skills/query-optimization-patterns/SKILL.md` | bottleneck-analyst, optimization-engineer | Execution plan analysis, index design, N+1 resolution, pagination |
| caching-strategy-selector | `.claude/skills/caching-strategy-selector/SKILL.md` | optimization-engineer | Cache Aside/Write Through/Behind, invalidation, stampede prevention |
