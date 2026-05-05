# Cursor plugins

Official Cursor plugins for popular developer tools, frameworks, and SaaS products. Each plugin is a standalone directory at the repository root with its own `.cursor-plugin/plugin.json` manifest.

## Plugins

| `name` | Plugin | Author | Category | `description` (from marketplace) |
|:-------|:-------|:-------|:---------|:-------------------------------------|
| `continual-learning` | [Continual Learning](continual-learning/) | Cursor | Developer Tools | Incremental transcript-driven memory updates for AGENTS.md using high-signal bullet points only. |
| `cursor-team-kit` | [Cursor Team Kit](cursor-team-kit/) | Cursor | Developer Tools | Internal team workflows used by Cursor developers for CI, code review, shipping, local automation, and verification. |
| `create-plugin` | [Create Plugin](create-plugin/) | Cursor | Developer Tools | Scaffold and validate new Cursor plugins. |
| `agent-compatibility` | [Agent Compatibility](agent-compatibility/) | Cursor | Developer Tools | CLI-backed repo compatibility scans plus Cursor agents that audit startup, validation, and docs against reality. |
| `cli-for-agent` | [CLI for Agents](cli-for-agent/) | Cursor | Developer Tools | Patterns for designing CLIs that coding agents can run reliably: flags, help with examples, pipelines, errors, idempotency, dry-run. |
| `pr-review-canvas` | [PR Review Canvas](pr-review-canvas/) | Cursor | Developer Tools | Render PR diffs as interactive Cursor Canvases organized for reviewer comprehension — groups changes by importance, separates boilerplate from core logic, and highlights tricky or unexpected code. |
| `docs-canvas` | [Docs Canvas](docs-canvas/) | Cursor | Developer Tools | Render documentation — architecture notes, API references, runbooks, and codebase walkthroughs — as a navigable Cursor Canvas with sections, table of contents, diagrams, and cross-references. |
| `cursor-sdk` | [Cursor SDK](cursor-sdk/) | Cursor | Developer Tools | Build apps, scripts, CI pipelines, and automations on top of the Cursor TypeScript SDK (@cursor/sdk) — runtime selection, auth, streaming, MCP, error handling, and ready-to-extend integration patterns. |

Author values match each plugin’s `plugin.json` `author.name` (Cursor lists `plugins@cursor.com` in the manifest).

## Repository structure

This is a multi-plugin marketplace repository. The root `.cursor-plugin/marketplace.json` lists all plugins, and each plugin has its own manifest:

```
plugins/
├── .cursor-plugin/
│   └── marketplace.json       # Marketplace manifest (lists all plugins)
├── plugin-name/
│   ├── .cursor-plugin/
│   │   └── plugin.json        # Per-plugin manifest
│   ├── skills/                # Agent skills (SKILL.md with frontmatter)
│   ├── rules/                 # Cursor rules (.mdc files)
│   ├── mcp.json               # MCP server definitions
│   ├── README.md
│   ├── CHANGELOG.md
│   └── LICENSE
└── ...
```

## License

MIT

## Cross-host installation

Skills from 9 plugins in this repo (all except `agent-compatibility`) are available on Claude Code, Codex, and Gemini CLI. Each plugin's skills are cherry-picked — agents, rules, hooks, and MCP servers are Cursor-only and not exposed to other hosts.

### Claude Code

Install a specific plugin by pointing at its subdirectory:

```
/plugin install ./cli-for-agent
```

Or browse the full list via the Claude Code marketplace manifest at `.claude-plugin/marketplace.json`.

### Codex

The Codex marketplace manifest is at `.agents/plugins/marketplace.json`. Install per the Codex install flow, pointing at each plugin's subdirectory.

### Gemini CLI

Install a plugin locally:

```
gemini extensions link ./cli-for-agent
```

Remote install (replace `<owner>/<repo>` with the actual GitHub path):

```
gemini extensions install https://github.com/<owner>/<repo> --subdir cli-for-agent
```

For Gemini gallery listing, tag the GitHub repository with the topic `gemini-cli-extension`.

### Notes

- `agent-compatibility` is Cursor-only. Its skill (`check-agent-compatibility`) depends on Cursor-specific subagents and is not available on other hosts.
- Replace `cli-for-agent` in the examples above with any of the 9 compatible plugin names: `cli-for-agent`, `continual-learning`, `create-plugin`, `cursor-sdk`, `cursor-team-kit`, `docs-canvas`, `pr-review-canvas`, `ralph-loop`, `teaching`.
