# Decisions: /never-again skill

Confirmed with the user on 2026-12-07 (careful-planning session in CardiganApp).

## Summary

`/never-again` is a user-level, repo-independent skill that turns code feedback into checks that catch the pattern every time. It takes a code location plus reason, or the unresolved review comments of a GitHub PR, keeps only issues a tool can check, and for each pattern proposes the best enforcement (an existing or new tool, wired into PRISM when installed). After the user's OK it builds the rule, proves it, fixes the instruction that taught the pattern, and logs the lesson.

## Decisions

### D1 — Name and trigger
- **Decision**: `/never-again`, slash command only. No automatic triggering.
- **Alternatives**: `/anti-pattern` (rejected by the user), `/make-it-better` (already taken), `/codify`, `/lock-in`, `/harden`; auto-start on corrections.
- **Why**: The user wanted a unique name; a web search found no existing skill with it.

### D2 — Scope
- **Decision**: Generic, independent of any repo. Works in all three Cardigan repos (mobile, backend, web) and others.
- **Alternatives**: This repo only.

### D3 — Workflow independence
- **Decision**: Independent of OpenSpec, TDD or any other planning workflow.
- **Alternatives**: Skill analyzes, OpenSpec builds; split by size.

### D4 — PRISM awareness
- **Decision**: The skill knows PRISM, detects whether it's installed, reads `.prism/prism.yml` for existing gates and steps, and picks the gate for a new check by cost (edit, turn, commit, push).

### D5 — Repos without PRISM
- **Decision**: Still works. Adds the rule to the tool, states that it only runs when the tool runs, and suggests installing PRISM or adding a CI step.
- **Alternatives**: Refuse; wire a git hook or CI step itself.

### D6 — Input
- **Decision**: Either the user points at code (location plus reason), or the skill fetches review comments from a GitHub PR on request.
- **Alternatives**: Only a fixing diff; only a description.

### D7 — PR source and filter
- **Decision**: GitHub only, through `gh`. Unresolved threads from people and bots. Only issues a tool can check are kept; the rest are dropped without being listed.
- **Alternatives**: Other hosts; people only; include resolved threads; list or offer guidance for the leftovers.

### D8 — PR access
- **Decision**: Read only. Never posts, replies or resolves threads.
- **Alternatives**: Reply with the rule that now enforces the comment.

### D9 — Focus
- **Decision**: Issues a tool can catch every time: static analysis, architecture checks, duplication, mutation testing and similar, including tools the repo doesn't use yet. New tools become PRISM steps.

### D10 — Tool research
- **Decision**: Web search allowed. A new tool is only ever a proposal and needs the user's OK.
- **Alternatives**: Own knowledge only; existing tools only.

### D11 — Flow
- **Decision**: Analyze, find all occurrences, propose (rung, tool, false-positive risk, violation count), stop for the user's OK, then build.
- **Alternatives**: Propose only; user picks each time.

### D12 — Several findings
- **Decision**: Group duplicates into one list of patterns. The user picks which to handle; each gets its own proposal and build.
- **Alternatives**: One combined proposal.

### D13 — Existing violations
- **Decision**: The proposal shows the count; the user chooses to fix all now or use the tool's baseline.
- **Alternatives**: Always fix; always baseline.

### D14 — Proof
- **Decision**: The original snippet must trigger the rule and the fixed version must pass, plus the tool's own rule tests where it has them.
- **Alternatives**: Rule tests only.

### D15 — Rollout
- **Decision**: With PRISM, the new rule blocks right away. No report-only period.
- **Alternatives**: Report-only first; decided per rule.

### D16 — Cause
- **Decision**: Search instruction files and skills for whatever taught the pattern, and fix the source.
- **Alternatives**: Rule only.

### D17 — Written guidance as last resort
- **Decision**: Only when no tool can catch the pattern. Goes into a scoped rule file. `CLAUDE.md`/`AGENTS.md` only if it truly applies to the whole project; those files are mainly for pointers, not rules.
- **Why**: The user's later answer overrides the first one ("primarily the system prompt").

### D18 — Lessons log
- **Decision**: `docs/lessons.md` in the target repo, one line per lesson: pattern, why, how it's enforced, date.
- **Alternatives**: No log; `.never-again/lessons.md`; ask per repo.

### D19 — Commits
- **Decision**: The skill says nothing about committing. The repo's own instructions already decide that.
- **Alternatives**: Follow the repo's commit rules explicitly; never commit.
- **Why**: Revised by the user after the first draft: repo instructions apply anyway.

### D20 — Install location
- **Decision**: `~/.claude/skills/never-again/`, user level. The content is agent-neutral (plain `SKILL.md`) and writes to `CLAUDE.md`, `AGENTS.md` or rule files, whichever the repo uses.
- **Alternatives**: Its own repo copied per project; committed in each repo.
- **Trade-off accepted**: Only the user, in Claude Code, has it installed.

### D21 — Out of scope
- Automatic triggering, PR hosts other than GitHub, posting to PRs, report-only rollout.

### D22 — Built-in rules before custom rules
- **Decision**: Before proposing a custom rule, check the full built-in rule list of the tools and libraries the repo already uses, including rules that are off by default. A fitting built-in rule always wins. The proposal names the rules checked.
- **Why**: Added by the user on 2026-12-12.
