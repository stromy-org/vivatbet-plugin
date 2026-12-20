# Vivatbet Deliverables

Claude plugin for Vivatbet: branded documents through stromy-format and verified contact lookups through the toolkit connector

## Prerequisites

- Claude Code v2.1.49+
- Node.js 18+, Python 3.11+ with [uv](https://docs.astral.sh/uv/)
- GitHub access to this repo (`gh auth login`)

## Installation

Via marketplace:
```bash
/plugin marketplace add stromy-org/vivatbet-marketplace
/plugin install vivatbet
```

For local development:
```bash
git clone https://github.com/stromy-org/vivatbet-plugin.git
cd vivatbet-plugin
npm install
uv sync
claude --plugin-dir .
```

## Skills

Skills are split between MCP-hosted stubs (fetched at runtime via
`ReadMcpResourceTool`) and locally-authored skills (frontmatter `_local: true`).
See `skills/README.md` for the maintenance workflow.

## Maintenance

This plugin is a **product**, not a coding workspace: it ships no
agent-instruction files (no `AGENTS.md`/`CLAUDE.md`/copilot) and keeps only
`.mcp.json` (+ its `.agents/mcp.json` source) for MCP wiring. Maintaining it is
an operator task driven by the `plugin-maintain` skill in stromy-org
(`/plugin-maintain`, run against this plugin) — the skill is deliberately not
shipped here.

## Other AI hosts

The same package compiles a manifest for every host in its `targets`
(`.agents/plugin-package.yml`): Codex, ChatGPT, Cursor, GitHub Copilot, VS Code,
Kiro and the others read this repository directly.

**Codex tip (optional).** Codex lists each skill by its name and path only, so
the skill name is what Codex routes on. To have Codex also read each skill's
description, add this to `~/.codex/config.toml` (if a `[features]` table is
already there, add only the second line under it):

```toml
[features]
omit_skill_descriptions = false
```

## Updating

```bash
/plugin update vivatbet
```

## License

See [LICENSE](LICENSE) for terms.
