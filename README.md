# mistral-skill

> Agent Skill (per the [agentskills.io](https://agentskills.io) open standard) that activates the [`mistral-mcp`](https://github.com/Swih/mistral-mcp) MCP server inside any compatible host.

The skill itself is a single `SKILL.md` at the repository root. It is consumed by Claude Code, Cursor, OpenAI Codex, GitHub Copilot, Hermes Agent, OpenClaw, and any other host that follows the Agent Skills specification.

## Install

Most hosts auto-discover skills from a Git repository. Generic install:

```bash
npx skills add Swih/mistral-skill
```

Or copy `SKILL.md` into the host's skills directory (for example `~/.claude/skills/mistral-mcp/` for Claude Code, `~/.hermes/skills/mistral-mcp/` for Hermes Agent).

The skill itself is a thin layer — the work is done by the [`mistral-mcp`](https://github.com/Swih/mistral-mcp) MCP server. You also need it installed:

```bash
npm install -g mistral-mcp
export MISTRAL_API_KEY="..."
```

## What the skill does

It tells the host *when* to route a subtask to Mistral instead of the primary model, with concrete triggers per tool: OCR, audio (Voxtral), Codestral FIM, moderation, classification, embeddings, batch.

Read [`SKILL.md`](./SKILL.md) for the full content.

## Maintainer note

This skill is maintained by the author of [`mistral-mcp`](https://github.com/Swih/mistral-mcp). It is published under MIT and is not a paid placement.

## License

MIT — see [`LICENSE`](./LICENSE).
