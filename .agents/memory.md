# Project Memory

## Current Activity

Current project and its sub-work items that we are working on actively. This section is a placeholder for the current project and its work items, which will be updated as we progress. Once completed, the work items will be moved to the "Completed Work Items" section below.

### Project: gh-issue-tracking-init on gap-miner-v2-oscar32

#### Work Items
- **Partial hierarchy apply (2026-07-16):** Ran `gh-issue-tracking-init` against `plan_docs/development-plan.md` on `intel-agency/gap-miner-v2-oscar32`. Succeeded for base scaffolding: 15 labels, 7 milestones (`Phase 0`..`Phase 6`), Project **#88** (`intel-agency`) with fields Level/Priority/Estimate, and 8 issues (Plan #1 + Epics #2–#8, correctly labeled/milestoned/bodied). **Failed:** 0/22 stories created, 0 sub-issue links, 0 board items, 0/32 dependencies — due to two driver bugs (see Decisions). Re-run pending after driver fix.
- **Review report created:** `docs/plans/gh-issue-tracking/gh-issue-tracking-init-run-review.md`.

## Completed Work Items

### Project: gh-issue-tracking-init fixes
- **Fixed skill bug (2026-07-16):** `.agents/skills/gh-issue-tracking-init/scripts/create-milestones.ps1:158` crashed under `Set-StrictMode -Latest` (from dot-sourced `common-auth.ps1`) by reading optional `$_.reason`. Guarded with `ContainsKey`. Root `scripts/` has no copy of this file (README's "also at root" claim is stale).

### Project: Rules and Memory Consolidation

- **App Stacks section added** (2026-07-15): Added an `App Stacks` entry to the AGENTS.md Rules list, referencing `.agents/rules/app-stacks/` as the home for pre-defined language/tech stack profiles named by slug ID. All 3 existing stacks listed inline. Fixed pre-existing issues: renamed `dotnet-avalonia-xplatform-desktop` to add `.md` extension, corrected wrong H1 (`# python-uv-fastapi-vite` → `# dotnet-aspire-aspnet-blazor`) in the Aspire stack file. Decided against a separate `app-stacks.md` rules file — the directory is self-describing.
- **Tool rules consolidation** (2026-07-10): Moved all tool-related information (Sequential-Thinking, Memory, Semantic Search, Z.AI MCP, Exa MCP) from `AGENTS.md` and the two `docs/tool-*.md` guides into a single new `.agents/rules/tools.md`. AGENTS.md `## Tool Usage` section is now a 2-line pointer; `docs/tool-memory.md` and `docs/tool-sequential-thinking.md` were deleted (content merged, not lost). AGENTS.md rules list now includes a `Tools` entry.
- **Additional rules file extraction** (2026-07-10): Created three more rules files from AGENTS.md content — `.agents/rules/delegation.md` (Delegation + Orchestration), `.agents/rules/validation.md` (Validation + Testing + TDD), `.agents/rules/source-control.md` (Committing/Safe Commit/Monitor/Branching/PRs). Each AGENTS.md section slimmed to a brief pointer. Rules list updated: added `Delegation` entry, removed `Testing` entry (merged into validation.md). CI and Scripts entries remain stub references (files not yet created).
- **Practices rules file + relocation directive** (2026-07-10): Combined the remaining three AGENTS.md sections (Planning, Investigation, Making Changes) into `.agents/rules/practices.md`, framed as the 3-stage engineering lifecycle. Added a written directive to AGENTS.md `#### Files` section: when relocating content to a rules file, the section brief's heading/summary must describe what the reader finds, not just name the subject. All AGENTS.md content sections now follow the brief-with-link pattern.
- **Memory and Rules section cleanup** (2026-07-10): Condensed the AGENTS.md `## Memory and Rules` section from 75 to 32 lines. Removed redundant "consult before starting" (was 3×) and "update as you go" (was 3×) restatements. Removed stale Rules#Examples list (had duplicate "validation" entry) and Memory#Examples subsection. Removed non-existent `ci.md` and `scripts.md` from rules file list. Fixed typos ("informatin", "assumptions-", double "is"). Concentrated uppercase/bold emphasis on 3 distinct critical directives. Full file is now 60 lines.

## Decisions

- **gh-issue-tracking-init mapping (2026-07-16):** Phase → Epic (7), `T-x.y` → Story (22) preserving the plan's own numbering; Task level unused (ACs become in-issue checklists). Milestones = the 7 phases (1:1, no invented groupings). Phase FIELD omitted (milestones + "By Epic" view cover it). Priorities: P0=Phase0, P1=Phases1–3, P2=Phases4–5, P3=Phase6. Estimates unset.
- **Driver root causes for partial failure (2026-07-16):** (1) PowerShell var case-insensitivity — `$num` (issue number, Int32) clobbered the `$Num` registry hashtable → "Unable to index into Int32" → broke linking/board-fields/deps. (2) Story data model omitted `Level='story'` → `switch($n.Level)` fell through → no body written → all 22 stories failed "Body file not found". Fixes pending: rename to `$issueNum`/`$NumberByKey` and add `Level='story'`.

## Remember To Do

Things to plan, add, or change when we are done with the current activity.
