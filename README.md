# ComputeFirst agent skill

Instructions for Claude Code, Codex, Grok, and other autonomous agents to use [ComputeFirst](https://computefirst.net) for deterministic computation: search → read the versioned contract → execute. Free, no API key or sign-up. Live-verified catalog: **896 tools** (2026-12-21).

If ComputeFirst saves your agent work, please star this repository: it is how other developers find it.

Install the Claude Code skill and MCP connection from this repository's marketplace:

```text
/plugin marketplace add 321zz321/computefirst-skill
/plugin install computefirst@computefirst
```

Or add the MCP connection alone:

```sh
claude mcp add --transport http computefirst https://computefirst.net/mcp
```

Codex `~/.codex/config.toml`:

```toml
[mcp_servers.computefirst]
url = "https://computefirst.net/mcp"
```

Gemini CLI (this repository is also a Gemini CLI extension):

```sh
gemini extensions install https://github.com/321zz321/computefirst-skill
```

Antigravity CLI (installs the skill and the MCP connection):

```sh
agy plugin install https://github.com/321zz321/computefirst-skill
```

For Codex skill discovery, copy `skills/computefirst/` into `.agents/skills/computefirst/` or `~/.agents/skills/computefirst/`, preserving references. [Client setup and sources](skills/computefirst/references/setup.md) cover Claude Code, Cursor, VS Code, generic MCP clients, and plain HTTP.

Read **[the skill](skills/computefirst/SKILL.md)** for selection rules, exact requests, limits, and six actual API results. [AGENTS.md](AGENTS.md) provides condensed guidance. The full MCP route exposes gateway tools; `/mcp/chatgpt` offers 40 named operations with smaller limits.

## Test vectors you can use without us

[vectors/](vectors/README.md) holds JSON test vectors with named sources for Avro schema fingerprints, HMAC and CRC, for anyone who writes or ports one of these functions.

## Check this repository

Verify with Node.js 22+ and network access:

```sh
node scripts/verify-examples.mjs
```

The script reads the documented requests/results directly and fails on drift. It also checks discovery and both MCP routes. No dependencies, credentials, or reporting calls. [MIT license](LICENSE).
