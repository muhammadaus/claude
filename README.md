# Claude Code Configuration

My Claude Code settings, agents, and project configurations.
This repo lives directly at `~/.claude/` — runtime data is gitignored.

## Structure

```
~/.claude/
├── agents/                   # Custom subagents
│   ├── code-reviewer.md
│   ├── debugger.md
│   ├── refactorer.md
│   └── test-writer.md
├── plugins/                  # Plugin configuration
│   ├── known_marketplaces.json
│   ├── blocklist.json
│   └── installed_plugins.json
├── settings.json             # Permissions & model config
├── settings.local.json       # Local overrides
└── projects/                 # Project-specific CLAUDE.md files
    ├── Autonomous-coding-CLAUDE.md
    ├── Email-replier-CLAUDE.md
    ├── KaiSign-Extension-CLAUDE.md
    └── Snaps-erc7730-CLAUDE.md
```

## Agents

| Agent | Purpose |
|-------|---------|
| `code-reviewer` | Review code for bugs, security, best practices |
| `debugger` | Trace code paths, identify root causes |
| `refactorer` | Clean up code structure |
| `test-writer` | Generate unit/integration tests |
