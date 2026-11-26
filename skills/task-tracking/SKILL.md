---
name: task-tracking
description: "MANDATORY check at the start of every session and every new task, not an optional/topical skill: the trigger is 'a new task is starting', never topic relevance. Read ~/.task-tracking/context.md (the index of tracked tasks); if the current work matches an active task, auto-resume in its directory (read its files before exploring code, write to them as you work) without asking. If the work is new and big (multi-step, architectural, spans multiple files or likely to outlive this session), ask whether to track it; never prompt for small one-off asks. Also use when invoked by name, or whenever tracking, documenting or logging progress on a task is requested; then tracking is assumed, so only ask for what is missing (usually the task name). A tracked task's directory is its full memory: decisions, postponed and rejected plans, reference material, prompts and scratch work, so a continuing agent never repeats what was tried, dropped or deferred."
---

# Task Tracking

All trackable tasks live under one root, one directory per task, with one index file:

```
~/.task-tracking/
├── context.md          index of every task ever tracked
└── <task-name>/        one directory per task
```

- Resolve `~` to the absolute home directory before passing a path to a file tool; many
  write tools do not expand `~`. In shell, use `"$HOME/.task-tracking"`, never a quoted
  `"~/.task-tracking"` (quoted `~` creates a literal `~` folder).
- `context.md` is the index: which directory each task lives in, its status, and enough
  description to match future prompts against it. It is authoritative over guesswork about
  what is being worked on.
- If `~/.task-tracking/context.md` does not exist, create it with this template:

```markdown
# Task Tracking — Index

One row per task ever tracked. Never delete a row; mark it `done` instead. Match new prompts
against the Description / keywords column before asking to track something new.

| Task | Dir | Status | Created | Repos / links | Description / keywords |
|---|---|---|---|---|---|
```

---

## Step 0 — every session, every new task (always, no exceptions)

1. Read `~/.task-tracking/context.md` (create it from the template if missing).
2. Does the current request match an **active** tracked task (by topic, repo, keywords;
   your judgement)? If yes: **auto-resume, silently.** Don't ask for confirmation first;
   that is the whole point of tracking.
   - Read the task's `README.md`, then the "Resume here" block in `progress.md`, then the
     decisions and rejected plans, before exploring code elsewhere.
   - **Verify the notes against reality before acting on them.** Check `git log` /
     `git status` in the repos the task lists, and confirm the files, branches and commits
     it mentions still exist. Notes go stale; where they disagree with reality, reality
     wins. Fix the notes and log the discrepancy.
   - Keep writing to the task's files as you work.
3. No match? Decide if the new task is worth tracking:
   - **Small/petty** (a quick fix, a one-off question, a single-file edit, anything that
     resolves in one sitting) → do nothing, proceed normally. Don't ask.
   - **Big/long** (multi-step, touches multiple files, involves architectural or design
     decisions, or is likely to outlive this session/context window) → ask whether to
     track it. If yes and no task name was given, ask for one.

## Step 1 — starting a new tracked task

1. Get a task name (if not already given). Use a unique kebab-case slug that says what the
   task is, e.g. `checkout-retry-bug` or `migrate-auth-to-oauth`, not `task-1` or `fix`.
2. Create the directory `~/.task-tracking/<task-name>/`.
3. Use it as the task's working memory. **Freeform naming**: no fixed file layout is
   imposed; name files however fits the task (a PLAN.md, a blueprint, design notes, review
   docs, whatever the task actually needs). But **nothing gets omitted**; see the required
   categories below. Write to it as you go, not only at the end.
4. Add a row to `context.md`: task name, directory, status `active`, created date, the
   repos/branches/tickets involved, and a description plus keywords. Pick keywords a future
   prompt is likely to contain: component and service names, error messages, ticket IDs,
   library names.

## Step 2 — direct invocation (by name, or a direct ask to track/document/log progress)

Tracking is assumed; don't ask "do you want to track this", only ask for whatever is
missing (typically the task name). If the current work already matches an existing active
task in `context.md`, say so and continue there instead of creating a duplicate, unless a
separate one is wanted.

---

## Required categories — nothing gets omitted

| Category | What it is | A layout that works |
|---|---|---|
| **Progress log** | A short "Resume here" block at the top (current state only, overwritten), followed by a dated, append-only log of what happened, session by session. | `progress.md` |
| **Decisions** | An ADR-style log: every non-trivial choice, with the reasoning, even small ones. Never delete an entry; supersede it in place. | `context/decisions.md` |
| **Future / postponed plans** | Work that is still wanted but not yet scheduled, or was deferred mid-flight ("moved to a later phase"). Distinct from rejected: this *will* happen, just not now. | `backlog.md`, or a "Moved, not rejected" section in the rejected-plans doc |
| **Rejected plans / aspects** | Anything **proposed, specified, or partly built, then deliberately dropped**, with the reason and the date. 🔴 Never delete a row here; a dropped idea that vanishes from the docs gets re-proposed by a future session that has no memory of the conversation that killed it. | `rejected-plans.md` |
| **Reference material** | Source docs, links, screenshots, samples, prior-art research: anything read or cited while working the task, kept so a future session doesn't have to re-fetch or re-derive it. | `reference/` |
| **Prompts** | The actual instructions given, close to verbatim, especially anything spec-like (UI specs, requirements) that later gets referenced when deciding what was actually asked for. | `prompts/` (numbered files, or named by topic) |
| **Scratchpad** | Throwaway probes, experiments, one-off scripts used to investigate something; kept, not deleted, in case the same question comes up again. | `scratchpad/` |
| **Context / current state** | What the system looks like today, what is being changed and why, the relevant repo/file map. | `context/current-state.md` |
| **Index** | One entry-point file that tells a fresh session where to look for what, plus a one-paragraph summary, any non-negotiable constraints, and every repo path, branch, commit, PR and ticket the task touches. | `README.md` |

A task too small to need all of these is a task too small to be tracked in the first place
(see Step 0's small/petty rule). For anything that *is* tracked, treat this list as a
checklist to sweep before ending a session on it: not every category needs an entry every
session, but none should stay silently unaddressed once it becomes relevant.

### Rejected vs. postponed — don't conflate them

- **Rejected** = considered, and a call was made not to do it. Record the reason. It stays
  rejected until it is explicitly said that the reason no longer holds.
- **Postponed / future** = still wanted, just not now, or actively moved to a later phase.
  It is a backlog item, not a dead end.

Getting this distinction wrong is exactly how a rejected idea gets silently re-proposed as
"obviously good" by a later session.

---

## Working rules

- **Keep "Resume here" short and current.** The block at the top of `progress.md` holds the
  current state only, in roughly 15 lines, and is overwritten on every update. History goes
  in the append-only log below it. Never let the resume block grow into a second log; a
  broad, stale resume note pulls the next session into outdated assumptions.
- **Write at checkpoints, not only at the end.** Update the task files before context
  compaction, before long-running commands, before spawning subagents, after each
  milestone, and whenever a decision is made. A half-finished step gets written down
  half-finished, never held in your head until a "clean" stopping point; sessions often end
  mid-step.
- **Flip checklist items, never rewrite them.** Keep multi-item plans as a checklist
  (`- [ ]` / `- [x]`) or a `status.json`, and only change an item's status. Don't reword or
  delete items to make progress look tidier; an item that is no longer wanted moves to
  rejected plans or the backlog, with a reason.
- **Done means verified.** When an item is marked done, record the evidence next to it: the
  command or test that was run and its result (e.g. `npm test — 142 passed, 2026-11-26`).
  Work that was written but not checked is recorded as "implemented, not verified".
- **End every session with a handoff.** Before ending a session on a tracked task, update
  "Resume here" with:
  - **Done:** what was finished this session.
  - **In progress:** anything half-done, with the exact stopping point.
  - **Next step:** the first concrete action for the next session.
  - **Open questions:** decisions waiting on someone.
  - **Blockers:** anything preventing progress, and who or what can unblock it.
- **Cross-reference everything.** Record every repo path, branch, commit, PR and ticket the
  task touches in its `README.md` and in the `Repos / links` column of `context.md`. When
  two tasks affect each other, link them from both sides and note the constraint.
- **Attribute every log entry.** Start each progress-log entry with the date and the agent
  or harness that did the work, e.g. `### 2026-11-26 — Codex`, so a mixed-harness history
  stays readable.
- **One writer per file.** When several agents work the same task in parallel, give each its
  own file (e.g. `progress-<agent>.md`, or a subdirectory under `scratchpad/`), or let one
  agent own the shared files and merge the others' notes in. Never let two agents write the
  same file.
- **Never store secrets.** Task files are plaintext in the home directory. Never write API
  keys, tokens, passwords, private keys, credentialed connection strings, or customer or
  personal data into them. Record where a secret lives instead (an env var name, a vault
  path).

## Keeping `context.md` current

- Update the status field as things change: `active` → `paused` / `done`.
- **Never delete a row.** A finished task stays listed as `done`; a task that vanishes from
  the index gets re-created from scratch by a future session that has no memory of it.
- If a tracked task is put on hold, mark it `paused` rather than leaving it `active` (an
  auto-resume match should skip paused tasks unless one is named directly).
- Keep the `Repos / links` and keywords columns up to date as the task spreads to new repos
  or picks up new terms.
