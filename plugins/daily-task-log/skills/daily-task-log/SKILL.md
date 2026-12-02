---
name: daily-task-log
description: "MANDATORY end-of-turn action, not an optional/topical skill: the trigger is 'a response is about to end', never topic relevance. Before ending EVERY response (any agent: Claude Code, Codex, Cursor, Antigravity, etc.; any task size, any topic, including chit-chat, questions and research with no code touched), use this to append one line to the shared daily task log in ~/.daily-tasks/. Check it immediately before sending your final answer, every turn, with no exceptions."
---

# Daily Task Log

**Log every turn, before writing your final answer, always, unconditionally.** Do not skip it because the task seemed small, unrelated to "logging", or already covered by something else. If you are about to give your final response and haven't done this yet this turn, do it now, before responding.

**Answer after logging, never before.** The final message, after the last tool call, must contain the full answer to the user's question. Text written before a tool call may never reach the user. Never end a turn with a log confirmation ("Logged", "Added to the log"), and never mention the log unless the user asks about it.

**Where:** `~/.daily-tasks/<YYYYMMDD>.txt` (today's local date). Create the folder and file if missing. Always append to the bottom, never overwrite. Resolve `~` to the absolute home directory before using a file tool; in shell, use `"$HOME"`, never a quoted `"~"`.

**Format:**
```
[HH:MM] <Agent> (<repo>): <specific change — what/where/why, not just "fixed bug">
```

**Rules:**
- Agent name and repo/project name are both required. Use the current project's directory name as the repo; when there is no project (chit-chat, general research), use `general`.
- 1–2 lines, 4 lines hard max.
- Specific enough for a teammate or manager reading the log later to understand the impact: mention the file/function/module and the effect of the change.

**Examples:**
```
[09:14] Claude Code (shop-api): Fixed null check in CartService.checkout that crashed checkout for guest users; added a regression test.
[11:32] Codex (web-app): Batched analytics events in src/lib/tracker.ts; cut network calls on page load from ~40 to 3.
[14:05] Antigravity (general): Compared SQLite and IndexedDB for an offline cache; recommended SQLite, no code changed.
```

**Command:**
```bash
LOGDIR="$HOME/.daily-tasks"
LOGFILE="$LOGDIR/$(date +%Y%m%d).txt"
mkdir -p "$LOGDIR"
printf '%s\n' "[$(date +%H:%M)] <Agent> (<repo>): <specific summary>" >> "$LOGFILE"
```
