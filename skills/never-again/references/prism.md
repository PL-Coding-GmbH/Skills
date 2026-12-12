# PRISM, for /never-again

PRISM is a verification framework that runs a repository's own commands at
the agent's edit, turn, commit and push moments. It ships no rules: it
enforces whatever tools the repository configures. So a new rule in a tool
PRISM already runs is enforced with no PRISM change.

The repository's `.prism/CONFIG.md` is the full key reference for its
version. Read it when you add or change a step; what follows is the part
this skill needs.

## Where things are

- `.prism/prism.yml`: the steps per gate. Protected: editing it asks the user.
- `./prism config show`: what the config resolves to. `./prism config check`:
  validate it.
- `./prism status`: what blocks, what is suppressed, baselines.
- `./prism doctor`: checks the install and plants each step's `proof`.
- `./prism run edit|turn|commit|push`: run a gate's steps now.

## Choosing the gate

| Gate | When | Time limit | Good for |
|---|---|---|---|
| `edit` | after each file edit, for that file | 60 s | single-file formatters and linters with a fast CLI; only gate with `fix` |
| `turn` | before the agent ends its turn | 30 min | fast checks over changed modules or the repo: lint, architecture tests, duplication |
| `commit` | before the agent's `git commit`, on what it will commit | 10 min | checks that must hold for every commit; keep them fast |
| `push` | before the agent's `git push` | 60 min | expensive checks: device tests, coverage floors |

Put a check at the cheapest gate where it can run reliably. Very expensive
checks (mutation testing) usually belong in CI, not in PRISM.

Notes:
- The subagent gate runs only the per-module steps of `gates.turn` (those
  using `{module}`, `{modules}`, `{modules:<task>}` or `{path}`). A
  whole-repo step doesn't run for subagents.
- Placeholders: `{file}` (edit only), `{module}`, `{modules}`,
  `{modules:<task>}`, `{path}`. `files:` limits a step to matching changes.

## A step

```yaml
gates:
  turn:
    - name: detekt
      run: ./gradlew {modules:detekt}
      files: "**/*.kt"
      baseline: {record: ./gradlew detektBaseline, files: "**/detekt-baseline.xml"}
      proof: {file: core/domain/src/commonMain/kotlin/PrismProof.kt,
              content: 'fun proof() = runCatching { 1 }', expect: ForbiddenMethodCall,
              clean: 'fun proof() = 1'}
```

- `proof`: the bad snippet the doctor plants, text the output must contain,
  and optionally a clean snippet that must pass. Add one for every step you
  create; for a new rule in an existing step, consider pointing the proof at
  the new rule if the step has none.
- `posture`: `observe` reports only, `enforce` blocks (default). A
  /never-again rule enforces at once: never add `observe` for it.

## Baselines

A step's `baseline` records today's findings in the tool's own baseline file,
so they stop blocking while new ones still fail. `./prism baseline` refuses
to run while any baseline file exists, so record a new step's baseline with
the step's own `record` command. `./prism baseline count|group|list` show
what is left; burning it down is separate work.
