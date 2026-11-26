# Coding Harness Plugins

Reusable skills and tools for coding agents, installable in Claude Code, Codex, Cursor, Antigravity,
and any tool that reads the [Agent Skills](https://agentskills.io) `SKILL.md` format.

## Included skills

| Skill | What it does |
|---|---|
| `task-tracking` | Keeps long-running tasks resumable across sessions and harnesses. Each tracked task gets a directory under `~/.task-tracking/` holding its progress log, decisions, backlog, rejected plans, prompts and references, indexed by `~/.task-tracking/context.md`. |
| `daily-task-log` | Appends a one-line summary of every turn to `~/.daily-tasks/<YYYYMMDD>.txt`, so you get one daily work log across every agent you use. |

## Install

### Claude Code

```bash
claude plugin marketplace add <owner>/coding-harness-plugins
claude plugin install coding-harness-plugins@coding-harness-plugins
```

### Codex

```bash
codex plugin marketplace add <owner>/coding-harness-plugins
codex plugin add coding-harness-plugins@coding-harness-plugins
```

### Cursor

- **Team marketplace** (Teams/Enterprise): Dashboard → Plugins & MCPs → Add Marketplace →
  Import from Repo → `https://github.com/<owner>/coding-harness-plugins`.
- **Local:** clone or symlink this repo to `~/.cursor/plugins/local/coding-harness-plugins`,
  then run **Developer: Reload Window**.

Then open **Customize** in the sidebar, find the plugin and select **Install**.

### Antigravity

```bash
agy plugin install https://github.com/<owner>/coding-harness-plugins
```

### Any other Agent Skills compatible tool

```bash
npx skills add <owner>/coding-harness-plugins
```

Or copy the folders under `skills/` into your tool's skills directory.

## Allow writes to the two data directories

Both skills write outside the current project, so sandboxed harnesses prompt or refuse
until you allow these paths.

**Codex** (`~/.codex/config.toml`, absolute paths):

```toml
[sandbox_workspace_write]
writable_roots = ["/home/<you>/.task-tracking", "/home/<you>/.daily-tasks"]
```

Or per run: `codex --add-dir ~/.task-tracking --add-dir ~/.daily-tasks`.

**Claude Code** (`~/.claude/settings.json`):

```json
{
  "permissions": {
    "allow": ["Edit(~/.task-tracking/**)", "Edit(~/.daily-tasks/**)"]
  }
}
```

## Layout

```
skills/<skill-name>/SKILL.md        the skills, shared by every harness
plugin.json                         portable manifest, read by Codex and Antigravity
.claude-plugin/plugin.json          Claude Code manifest
.claude-plugin/marketplace.json     Claude Code marketplace
.cursor-plugin/plugin.json          Cursor manifest
.cursor-plugin/marketplace.json     Cursor marketplace
.agents/plugins/marketplace.json    Codex marketplace
assets/icon.png                     plugin icon, shared by every manifest
```

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md`. The frontmatter `name` must equal the folder name
   (kebab-case, at most 64 characters), and `description` must be at most 1024 characters
   and say when the skill should trigger.
2. Bump `version` in `plugin.json`, `.claude-plugin/plugin.json` and
   `.cursor-plugin/plugin.json`; they must stay identical.
3. Validate:

```bash
claude plugin validate .
agy plugin validate . --strict
```
