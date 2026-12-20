---
name: issue
description: "Turn a rough idea, bug or task into a well-structured ticket: classify it, interview for gaps, check duplicates, then create it in whatever tracker is connected."
disable-model-invocation: true
---

# Create Ticket

Turn a rough description of something to do, fix, or document into a well-structured ticket. The skill works with any issue tracker. It classifies the input, interviews the user only for what is missing, checks for duplicates and related tickets, then creates the ticket with labels, priority, assignee, and (when it makes sense) a milestone and sub-issues.

## Guiding principles

- **Infer first, ask second.** Never ask for anything you can work out from the input, the conversation, the repo, or the tracker itself.
- **Mandatory vs. optional.** Each ticket type has a few mandatory fields. Everything else is optional, and every optional question must offer a skip option such as **"Skip – leave this out"**. A skipped section is left out of the ticket body completely: no empty headings and no "N/A".
- **Batch questions.** Use AskUserQuestion with up to 4 questions per call. Ask about the most important gaps first. Prefer multiple-choice answers with sensible options drawn from the input, and the user can always type their own. If AskUserQuestion isn't available, ask in plain text with numbered questions.
- **Never hardcode a tracker.** GitHub, Jira, Linear, GitLab, Notion, and others are all handled by detecting what is available in this session.
- **Don't invent facts.** Versions, steps, error messages, and numbers come from the user or from tools, never from guesses. Clearly label hypotheses as such.

## Workflow

### 1. Classify the ticket

Read the input and pick one type:

| Type | Signals |
|---|---|
| **Bug** | Something worked or should work and doesn't: errors, crashes, wrong output, "broken", "fails", regressions |
| **Feature / user story** | New capability or change in user-facing behavior: "add", "allow users to", "it would be nice if" |
| **Task / chore / refactor** | Internal work without user-facing behavior change: upgrades, migrations, cleanup, CI, tooling, docs |
| **Spike / research** | The output is knowledge or a decision, not shipped code: "figure out", "evaluate", "can we…?" |
| **Epic** | A large goal that clearly spans several independently shippable pieces of work |

If you're confident, don't ask. State the chosen type in one line at the start of the interview, for example "Treating this as a **bug**.", so the user can correct it. If the input could reasonably be two types, make the type the first question.

If the input really contains several unrelated things, propose splitting it into separate tickets before going further.

### 2. Detect the tracker and the destination

Look at the tools available in this session, including deferred tools (use ToolSearch with terms like `issue`, `github`, `jira`, `linear`, `gitlab`, `ticket`):

- **GitHub:** a GitHub MCP server, or the `gh` CLI (check `gh auth status`).
- **GitLab:** a GitLab MCP server, or the `glab` CLI.
- **Jira / Atlassian:** an Atlassian or Jira MCP server.
- **Linear:** a Linear MCP server.
- **Others:** Notion (a tasks or issues database), Asana, ClickUp, Shortcut, Azure DevOps, and similar.

Then decide:

- **Exactly one tracker:** use it without asking.
- **Several trackers:** ask which one, unless the conversation, the repo (for example a `.github/` folder or Jira keys in recent commits), or the user's wording makes it obvious.
- **None:** say so in one line. Suggest connecting one, and meanwhile produce the finished ticket as markdown they can paste.

Find the destination (repo, project, team, or board) in this order:

1. The user named it.
2. The current working directory is a git repo: parse `git remote get-url origin`.
3. The conversation or recent work points to it.
4. The tracker has only one project or repo the user can write to.

**If you can infer the destination, don't ask about it at all.** Otherwise ask, offering the most likely candidates (for example the user's recently updated repos or projects) as options.

### 3. Gather context from the tracker

Before interviewing, fetch the following in parallel where possible:

- **Duplicates and related tickets.** Search open *and* recently closed tickets with 2–3 different keyword queries built from the core nouns of the input: component, error text, feature name.
- **Existing labels**, including their descriptions.
- **Priority mechanism.** Check for a native priority field (Jira, Linear), a priority field on a GitHub Project, or priority labels such as `P0`–`P3`, `priority: high`, or `critical`.
- **Assignable people.** Use collaborators or assignees (GitHub), assignable users (Jira), or team members (Linear).
- **Milestones, sprints, or cycles**, and whether they are actually in use: are there open ones, and do recent tickets have them?
- **Issue templates or types.** On GitHub, check `.github/ISSUE_TEMPLATE/` and org-level issue types. On Jira, check the project's issue types and required fields. If a template exists for the chosen type, follow its structure and required fields, adding sections from this skill only where the template has no equivalent.

Decide what to do with the search results:

- **Likely duplicate (same problem or request):** stop and show it (title, number, state, link). Ask: *Comment on the existing ticket* / *Reopen it* (if closed) / *Create a new one anyway* / *Cancel*. If they choose to comment, draft the comment from the new information and post it.
- **Related but distinct:** note it in a "Related" section of the new ticket and, where the tracker supports it, add a real link (Jira issue links, Linear relations, GitHub `#123` references or sub-issue/parent links). Use related tickets to sharpen the description, for example "Follow-up to #123" or "Blocked by PROJ-45".

### 4. Interview for missing information

For the chosen type, work out which fields are already covered by the input and context. Ask only about the rest. Mandatory fields are asked without a skip option. Optional fields always include a skip option.

**Bug**
- Mandatory: summary · steps to reproduce · expected behavior · actual behavior
- Optional: environment (version, OS/device, browser, staging vs. prod, feature flags) · frequency (always / intermittent / once) · evidence (logs, stack trace, screenshots, request IDs) · impact and workaround · regression info (last known good version) · suspected cause

**Feature / user story**
- Mandatory: problem statement (what users can't do today, and who they are) · acceptance criteria (testable, ideally Given/When/Then)
- Optional: user story line ("As a…, I want…, so that…") · designs or mockups · edge cases and states (empty, loading, error, permissions, offline) · non-functional requirements (performance, accessibility, analytics, localization) · out of scope · success metric

**Task / chore / refactor**
- Mandatory: what and why · definition of done
- Optional: proposed approach · risks and what needs extra testing · rollout or migration notes · out of scope

**Spike / research**
- Mandatory: the question to answer · timebox · expected output (recommendation, prototype, decision record, follow-up tickets)
- Optional: options to evaluate · constraints · known prior art or links

**Epic**
- Mandatory: goal and value · high-level scope (list of pieces)
- Optional: success criteria · target timeline · open questions and key decisions · links to design docs

Interview tips:
- When the input already hints at an answer, offer it as the first option, for example "Expected: the user is redirected to the dashboard (from your description)".
- If an answer is vague ("it doesn't work"), ask one focused follow-up. Don't fire off another round of questions.
- Normally keep it to 1–3 rounds of questions in total. Don't drag the user through every optional field when the input is already solid. Group the optional ones and let the user skip them in one go.

### 5. Labels

- Apply existing labels that clearly fit the type, area or component, and platform. Match on name and description, and look at how similar recent tickets are labeled.
- **Propose a new label only when** a meaningful category is clearly missing *and* it would plausibly apply to future tickets, for example the repo has `area:*` labels but none for the area this ticket touches. Never create a label for a single ticket, and never create near-duplicates of existing ones (`bug` vs. `type: bug`).
- Creating labels needs the user's approval: include the proposal (name, color, description) as one question with *Create it* / *Skip*.
- If the tracker has native issue types (Jira, GitHub issue types, Linear), set the type there and don't duplicate it as a label.

### 6. Priority

- Use the tracker's native priority mechanism found in step 3. If there is none, don't invent a labeling scheme; mention the priority in the body only if the user gives one.
- Infer a suggested priority from impact: data loss, security, outage, or a blocked core flow is the highest; a workaround or few affected users is lower; nice-to-haves are the lowest. Offer the suggestion as the first option with a short reason, alongside the other levels and *Skip – no priority*.

### 7. Assignee

- **Several assignable people:** ask who should own it. Use the likely candidates as options (recent assignees on related tickets or the component's usual owner first) and always include **"Unassigned for now"**.
- **Only one possible assignee:** don't ask. Assign them only if the user implied they'll do it themselves ("I need to…", "remind me to…"); otherwise leave it unassigned.
- If the user already named someone, match them to the account and don't ask.

### 8. Milestones, sprints, and sub-issues (conditional)

**Milestones, sprints, and cycles:** suggest one only if the destination actively uses them, with the current or next open one as the default and *No milestone* as an option. Propose creating a new milestone only if the user mentions a release or deadline that has no milestone yet. That needs their approval.

**Splitting into sub-issues:** propose a split when the ticket is too big to finish as one unit of work. Signs of this:
- an epic,
- acceptance criteria that span several independent deliverables (for example backend API, Android UI, iOS UI),
- work that would clearly take more than a few days or touch several components or owners,
- or the user describing phases.

When splitting:
1. Propose the parent and a list of child tickets (title and one-line scope each), ordered by dependency. Ask: *Create parent + sub-issues* / *Single ticket only* / *Let me adjust the list*.
2. Give each child a short body: scope, acceptance criteria for that piece, and a reference to the parent. Child tickets inherit labels, milestone, and priority unless there's a reason not to.
3. Use the tracker's native hierarchy: GitHub sub-issues (`gh api -X POST repos/{owner}/{repo}/issues/{parent_number}/sub_issues -F sub_issue_id=<child issue id>`; this takes the child's numeric `id`, not its number), Jira epics with child issues or sub-tasks, Linear parent and sub-issues, GitLab epics or tasks. If there is no native hierarchy, put a task list of child links in the parent body.
4. Note dependencies between children ("Blocked by #…") where the tracker supports it.

Never split a small, clear ticket just because it's possible.

### 9. Assemble and create

Write the title as a specific, searchable statement:
- Bug: "[Area] symptom under condition", for example "Login fails with SSO when the email contains uppercase letters".
- Feature: an outcome, for example "Allow exporting reports as CSV".
- Task: verb + object, for example "Migrate image loading from Glide to Coil".
- Spike: the question, for example "Spike: can offline sync work without a backend schema change?"

Body structure, using only the sections that have content (example for a bug):

```markdown
## Summary
…

## Steps to reproduce
1. …

## Expected behavior
…

## Actual behavior
…

## Environment
- App version: …

## Evidence
<logs in a fenced code block, links to screenshots>

## Impact
…

## Related
- #123 (similar crash on the settings screen)
```

Other types use their field names from step 4 as headings in the same order. Format acceptance criteria and definitions of done as checklists (`- [ ]`). Use the tracker's markup: Markdown for GitHub, GitLab, and Linear; Jira wiki markup or ADF, depending on what the Jira tool expects.

Then create the ticket. Once the interview is finished, create it directly. Ask for no extra confirmation unless the run will create something beyond the single ticket that the user hasn't approved yet (new labels, a new milestone, or several sub-issues). Those were already approved in their own questions, so don't ask twice.

Order of operations: create any approved labels and milestone first → create the parent ticket with type, labels, priority, assignee, and milestone → create the children and link them to the parent → add relations to related tickets.

If a step fails (permissions, missing field, rate limit), retry once if the error suggests it. Otherwise report exactly which part didn't get set and how the user can finish it. Never claim something was created that wasn't.

### 10. Report back

Keep it short:
- a link to the created ticket (and to sub-issues, if any),
- one line listing type, labels, priority, assignee, and milestone that were applied,
- any duplicates or related tickets that were linked,
- anything that couldn't be set.

Don't repeat the full ticket body; the user can open it.
