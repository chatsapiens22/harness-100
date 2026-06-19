# API Client Generator Harness

API client SDK generation: a harness in which subagents collaborate to perform spec parsing, type generation, client code development, testing, and usage documentation.

## Structure

```
.claude/
├── agents/
│   ├── spec-parser.md       — Spec parser (OpenAPI/GraphQL/gRPC spec analysis, endpoint extraction)
│   ├── type-generator.md    — Type generation (request/response models, enums, unions, generic types)
│   ├── sdk-developer.md     — SDK development (HTTP client, authentication, pagination, retry)
│   ├── test-engineer.md     — Test engineer (unit/integration tests, mocking, snapshots)
│   └── doc-writer.md        — Documentation (README, API reference, usage examples, changelog)
├── skills/
│   ├── api-client-generator/
│   │   └── SKILL.md              — Orchestrator (subagent coordination, workflow, error handling)
│   ├── openapi-spec-patterns/
│   │   └── SKILL.md              — API spec analysis patterns guide
│   └── sdk-design-patterns/
│       └── SKILL.md              — SDK design patterns guide
└── CLAUDE.md                — This file
```

## Usage

Trigger the `/api-client-generator` skill, or make a natural language request such as "Generate an API client SDK."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — User input and API spec information
- `01_spec_analysis.md` — API spec analysis results
- `02_types/` — Generated type definition files
- `03_client/` — SDK client code
- `04_tests/` — Test code
- `05_docs/` — Usage documentation
