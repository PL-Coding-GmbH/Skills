---
name: never-again
description: Turn code feedback into a check that catches the pattern every time, so the same mistake can't come back. Takes a code location plus the reason it's wrong, or the unresolved review comments of a GitHub pull request, keeps only issues a tool can check, and proposes the strongest enforcement (an existing tool's rule, a custom rule, or a new tool), wired into PRISM when the repository has it. Builds it only after the user's OK. Use only when the user runs /never-again.
disable-model-invocation: true
argument-hint: "<file:line and why it's wrong> | pr <number>"
---

# Never again

You turn one piece of feedback about code into a check that runs on every
future change. The goal is determinism: a tool decides, not an agent's
memory. Written guidance is the last resort, and `CLAUDE.md` or `AGENTS.md`
is the last resort within that.

You analyze and propose on your own. **You build nothing until the user has
approved the proposal** (step 5). You never write to the pull request.

Works in any repository and with any build system. Use the repository's own
tools and conventions; read its instruction files (`CLAUDE.md`, `AGENTS.md`,
rule files) before you start, and follow them where they say which checks
must pass or that a dependency needs approval.

## 0. Learn the repository's enforcement setup

Do this once per run, before the first finding:

1. **PRISM.** If `.prism/prism.yml` exists, PRISM is installed. Read
   `references/prism.md` in this skill, then `.prism/prism.yml`, and run
   `./prism config show` to see which steps run at which gate. Without PRISM,
   go on: you still add the rule to the tool, and in step 8 you say it only
   runs when someone runs the tool.
2. **Tools already in place.** Find the linters, formatters, architecture
   tests, duplication and mutation tools the repo uses, how they are
   configured, and where custom rules live (a rule module, a plugin, a config
   file). Look at the build files, tool configs, CI files and existing
   custom rules with their tests. Their style is the model for anything you
   add.
3. **The lessons log.** Read `docs/lessons.md` if it exists. A lesson already
   in it is not built again: say which line covers it and, if the check
   didn't catch this case, treat it as a gap in that check.

## 1. Collect the findings

- **Location plus reason** (the usual input): the user names a place
  (`file:line`, a snippet, a diff) and says why it's wrong. That is one
  finding. If the reason is missing, ask for it in one short question.
- **`pr <number>`**: fetch the review comments as described in
  `references/github.md`. Only unresolved threads, from people and bots.
  Keep only comments about code style, conventions and structure that a tool
  could check: forbidden calls or imports, naming, placement of code,
  dependencies between layers or modules, duplication, missing tests of a
  kind a tool can detect. Drop everything else without listing it (logic
  bugs, taste, product questions, questions to the author).

If `gh` is missing, not logged in, or the PR can't be read, stop and say
exactly which command failed. Don't guess the comments.

## 2. Generalize each finding into a pattern

For each finding:

- Name the pattern in one sentence: what is forbidden or required, and where
  (all code, production only, one layer, one module type, test code).
- Read the code at the location to see the bad shape and, where the user or
  a fix shows it, the good shape.
- Search the whole repository for every occurrence and close variant. Count
  them and keep the list. This is the violation count for the proposal.
- Check whether an existing rule already almost covers it: a built-in rule
  switched off, a custom rule with too narrow a scope, an architecture test
  with a gap.

With several findings, merge the ones that are the same pattern and show the
list of patterns (one line each, with their sources). Ask the user which to
handle. Then take them one at a time through steps 3 to 8.

## 3. Find the cause

Search what the agent reads for something that taught this pattern: root and
nested `CLAUDE.md` and `AGENTS.md`, scoped rule files (`.claude/rules/`,
`.cursor/rules/`, `.github/instructions/`), and skills (`.claude/skills/`,
`.agents/skills/`, and any skill the repo's instructions point to). Look for
examples showing the bad shape, rules that contradict the pattern, and gaps
where an example omits the right shape. Note each source with its line. The
fix goes into the proposal.

## 4. Choose the enforcement

Go down this ladder and stop at the first rung that catches the pattern
reliably, with few false positives:

1. **Make it impossible.** A type, visibility, sealed hierarchy, module
   boundary or API change, so the wrong code doesn't compile.
2. **Turn on or configure an existing tool's built-in rule.** Before any
   custom rule, go through the full list of built-in rules of each tool and
   library the repo already uses (detekt, ktlint, ESLint and its plugins,
   Android Lint, and so on), for the version the repo pins, including rules
   that are off by default. A built-in rule that fits, even with some
   configuration, always wins over a custom one. Only go to rung 3 when none
   of them catches the pattern, and say in the proposal which ones you
   checked.
3. **A custom rule in a tool the repo already runs:** a linter rule plugin
   for single-file patterns, an architecture test framework for structure
   across files, a duplication threshold, a mutation or coverage threshold.
4. **A new tool.** Use web search to find what is current and maintained
   for this language and pattern (for example ast-grep or Semgrep for
   structural search, an architecture test library, a stricter linter). Note
   the version, licence, setup cost and how it runs from the command line. A
   new tool is a new dependency: it is only a proposal, and the repo's rules
   for adding dependencies apply.
5. **A test,** when the problem is behavior, not shape.
6. **Written guidance, the last resort,** only when no rung above can check
   it. Put it into a scoped rule file of the kind the repo already uses (for
   example `.claude/rules/<topic>.md` with `paths:`, `.cursor/rules/*.mdc`
   with `globs`, `.github/instructions/*.instructions.md` with `applyTo`, or
   a nested `AGENTS.md` in the folder it applies to). Use the root
   `CLAUDE.md` or `AGENTS.md` only when the rule truly applies to the whole
   project; those files are for pointers, not rules.

**Where it runs.** With PRISM, choose the gate from the cost of the check
(see `references/prism.md`). If the rule lands in a tool that already runs as
a PRISM step, no PRISM change is needed. Otherwise, the proposal adds a step.

## 5. Propose, then stop

Show the user, per pattern:

- **Pattern:** the one-sentence rule and where it applies.
- **Enforcement:** the rung, the tool and the concrete rule (name, what it
  matches, its message). If more than one option is reasonable, show up to
  two with their trade-off and recommend one.
- **False-positive risk:** what legitimate code could match, and how the rule
  avoids it or how a site is suppressed.
- **Existing violations:** the count, with the list or a sample. Ask: fix
  them all in this change, or record them in the tool's own baseline so only
  new code is blocked. Recommend fixing when there are few.
- **Gate:** with PRISM, the gate and the step (new or existing). Without
  PRISM, say the rule only runs when the tool runs, and suggest installing
  PRISM or a CI step.
- **Cause:** each instruction or skill source from step 3 and the change to
  it.
- **New dependency:** if any, with version and why.

Then wait. Build nothing until the user approves. Apply their changes to the
proposal before you start.

## 6. Build

In this order:

1. The rule, following the style of the repo's existing rules of that tool,
   with the tool's own rule tests where it has them (for example the unit or
   acceptance tests next to existing custom rules).
2. The existing violations: fixed, or recorded in the tool's own baseline,
   as the user chose. For a baseline, run the tool's record command for that
   step directly (PRISM's `./prism baseline` refuses once any baseline file
   exists).
3. With PRISM, the step in `.prism/prism.yml` when one is needed, with a
   `proof` (bad snippet, expected text, clean snippet). It enforces at once:
   never add an `observe` posture for it. The file is protected, so the user
   approves the edit. Then run `./prism config check`.
4. The cause: correct each instruction or skill source from step 3.
5. A line in `docs/lessons.md` (format below). Create the file if it doesn't
   exist.

## 7. Prove it

The rule is done only when all of these hold. Show the output of each:

- The original bad snippet triggers the rule, with the expected message.
  Plant it in a throwaway file where the rule applies, run the tool, then
  delete the file.
- The fixed shape passes. Same way.
- The tool's rule tests pass.
- The tool passes on the whole repository (or on everything outside the
  baseline).
- With PRISM: `./prism config check` passes, and when a step was added or
  changed, `./prism doctor` shows its proof passing.

If something fails, fix it and run the check again. If it can't be fixed
without changing what the user approved, stop and say why.

## 8. Report

Never write to the pull request.

Report in a few lines: the pattern, the rule and where it runs, the
violations fixed or baselined, the instruction sources corrected, and the
proof results. Without PRISM, repeat that the rule only runs when the tool
runs.

## The lessons log

`docs/lessons.md`, one table row per lesson, newest last:

```markdown
# Lessons

Patterns that came up in review and how they are enforced now. Written by
/never-again. Check here before adding a rule.

| Date | Pattern | Why | Enforced by | Runs at |
|---|---|---|---|---|
| 2026-12-07 | No `kotlin.Result` in production code | Typed errors go through the project's Result | detekt `NoKotlinResult` (cardigan rule set) | PRISM turn |
```

"Runs at" is the PRISM gate, `CI`, or `manual` when nothing runs it
automatically.
