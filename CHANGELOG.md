# CHANGELOG

## [2026-06-19] Modernization — Agent Teams → Subagents (Claude Code 2026-06 spec)

Fork of [`revfactory/harness-100`](https://github.com/revfactory/harness-100), re-validated
against the **current official Claude Code documentation** (code.claude.com, 2026-06) and
updated to the latest spec.

### Why (rationale, official-doc backed)
- **Agent Teams** (direct inter-agent `SendMessage`, shared task list) is *experimental and
  disabled by default* — it requires `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`
  ([agent-teams docs](https://code.claude.com/docs/en/agent-teams)). The original harnesses
  assumed it as the **default** execution mode, which no longer holds for a normal user.
- **Skills** must use an uppercase `SKILL.md` filename per the
  [Agent Skills standard](https://code.claude.com/docs/en/skills); the originals used `skill.md`.
- The GA, always-available mechanism is **Subagents** (main agent delegates via the Task tool;
  subagents report back to the main agent; no peer-to-peer messaging).

### Changed
1. **Skill filenames** `skill.md` → `SKILL.md` (630 files, ko+en) + all in-body path references.
2. **Default execution rewritten to Subagents** in all 200 orchestrators (ko 100 + en 100):
   "The main agent invokes the specialist subagents via the Task tool and coordinates them …
   outputs shared and cross-validated through `_workspace/` files."
3. `SendMessage` → "via main agent" coordination; `TaskCreate/TaskUpdate` → main `TodoWrite`.
4. Agent files: `Team Communication Protocol` → `Collaboration Protocol (Subagents)`.
5. Each orchestrator keeps Agent Teams as an **optional experimental opt-in note**
   (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`), since it is still a valid (if experimental) feature.

### Fixed (defects surfaced during re-validation)
- **en/27–30** (`data-pipeline`, `security-audit`, `performance-optimizer`, `open-source-launcher`):
  the original English translation was **corrupted at source** (garbled tokens like
  `inthisbefore team`, `5peoplethis`, `verificationrule`). Retranslated file-by-file from the
  clean Korean counterparts.
- **Human "team/colleague" mis-converted to "subagent"** in domain content — restored:
  startup pitch *team* slide (human co-founders), hiring *interview panel*, onboarding
  *stakeholders* (manager/mentor/buddy), sprint *capacity* estimation (person-days).
- **Grammar/조사**: `subagents collaborates` → `collaborate`; sentence-start capitalization;
  Korean particle `서브에이전트이` → `서브에이전트가`.
- **Legacy term**: `team coordination` / `팀 조율` → `subagent coordination` / `서브에이전트 조율`.

### Preserved (intentional — NOT changed)
- Agent Teams experimental opt-in notes (documented, gated behind the env flag).
- `team_name` in the Terraform module of `26-infra-as-code` (a legitimate HCL variable,
  unrelated to Agent Teams).
- `general-purpose` agent-type labels and all frontmatter (`name`, `description`).

### Verification
- `SendMessage` / `TaskCreate` / `TaskUpdate` / lowercase `skill.md` refs / damage markers: **all 0**.
- Subagents execution-mode standard block present in **200 / 200** orchestrators.
- Adversarial multi-agent review (workflow, 21 agents): **0 FAIL** (minor issues all remediated).

---

## 한국어 요약

3개월 전(2026-03경) 작성된 원본을 2026-06 현재 Claude 공식 문서 기준으로 **재검증·최신화**했다.

- **핵심 변경**: Agent Teams(실험적·기본 비활성) 전제 → **Subagents(GA) 방식**으로 기본 실행 재작성.
  `skill.md`→`SKILL.md`(630개), 오케스트레이터 200개 실행모드 표준화, SendMessage/TaskCreate 제거.
- **원본 결함 복구**: en 27~30 하네스의 깨진 영어 번역을 ko 기준으로 복구.
- **오변환 교정**: 인간 "팀/동료"가 "서브에이전트"로 잘못 치환된 도메인 콘텐츠(피치덱 팀 슬라이드,
  면접 패널, 온보딩 이해관계자, 스프린트 인원 추정) 복원 + 문법/조사 보정.
- **보존**: Agent Teams 실험 옵트인 노트, Terraform `team_name` 변수, `general-purpose` 타입.
