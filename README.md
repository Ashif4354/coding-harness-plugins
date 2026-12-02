# Coding Harness Plugins

Reusable skills and tools for coding agents, installable in Claude Code, Codex, Cursor, Antigravity,
and any tool that reads the [Agent Skills](https://agentskills.io) `SKILL.md` format.

## Plugins

Each skill ships as its own plugin, so you can install either one or both.

| Plugin | What it does |
|---|---|
| `task-tracking` | Keeps long-running tasks resumable across sessions and harnesses. Each tracked task gets a directory under `~/.task-tracking/` holding its progress log, decisions, backlog, rejected plans, prompts and references, indexed by `~/.task-tracking/context.md`. |
| `daily-task-log` | Appends a one-line summary of every turn to `~/.daily-tasks/<YYYYMMDD>.txt`, so you get one daily work log across every agent you use. |

## Install

### Claude Code

```bash
claude plugin marketplace add Ashif4354/coding-harness-plugins
claude plugin install task-tracking@coding-harness-plugins
claude plugin install daily-task-log@coding-harness-plugins
```

### Codex

```bash
codex plugin marketplace add Ashif4354/coding-harness-plugins
codex plugin add task-tracking@coding-harness-plugins
codex plugin add daily-task-log@coding-harness-plugins
```

### Cursor

- **Team marketplace** (Teams/Enterprise): Dashboard → Plugins & MCPs → Add Marketplace →
  Import from Repo → `https://github.com/Ashif4354/coding-harness-plugins`.
- **Local:** symlink each plugin folder you want to `~/.cursor/plugins/local/<plugin>`
  (for example `plugins/task-tracking` → `~/.cursor/plugins/local/task-tracking`),
  then run **Developer: Reload Window**.

Then open **Customize** in the sidebar, find each plugin and select **Install**.

### Antigravity

```bash
git clone https://github.com/Ashif4354/coding-harness-plugins
agy plugin install ./coding-harness-plugins/plugins/task-tracking
agy plugin install ./coding-harness-plugins/plugins/daily-task-log
```

### Any other Agent Skills compatible tool

```bash
npx skills add Ashif4354/coding-harness-plugins
```

Or copy the folders under `plugins/*/skills/` into your tool's skills directory.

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
.claude-plugin/marketplace.json            Claude Code marketplace, lists every plugin
.cursor-plugin/marketplace.json            Cursor marketplace
.agents/plugins/marketplace.json           Codex marketplace
plugins/<plugin>/skills/<skill>/SKILL.md   the plugin's skill, shared by every harness
plugins/<plugin>/plugin.json               portable manifest, read by Codex and Antigravity
plugins/<plugin>/.claude-plugin/plugin.json  Claude Code manifest
plugins/<plugin>/.cursor-plugin/plugin.json  Cursor manifest
plugins/<plugin>/assets/                   plugin icon, shared by its manifests
```

## Adding a plugin

1. Create `plugins/<plugin>/skills/<skill>/SKILL.md`. The frontmatter `name` must equal the
   folder name (kebab-case, at most 64 characters), and `description` must be at most 1024
   characters and say when the skill should trigger.
2. Copy the three manifests and `assets/` from an existing plugin, then set `name`,
   `description` and `version`.
3. Add the plugin to all three marketplace files.

When you change a plugin, bump `version` in its `plugin.json`, `.claude-plugin/plugin.json`
and `.cursor-plugin/plugin.json`; the three must stay identical.

Validate:

```bash
claude plugin validate .
claude plugin validate plugins/<plugin>
agy plugin validate plugins/<plugin> --strict
```
