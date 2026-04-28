---
name: mistral-mcp
description: Use Mistral AI through the mistral-mcp MCP server for OCR on multi-page PDFs and scanned images (Mistral OCR preserves layout, tables, columns), audio transcription and speech synthesis (Voxtral), inline code completion at a cursor position (Codestral fill-in-the-middle), deterministic content moderation and classification at scale, embeddings, and bulk low-reasoning text routed to Mistral's free Experiment tier (1B tokens per month). Use when the user provides a scanned PDF or image, attaches an audio file, asks for FIM code completion at a cursor position, runs moderation or classification at volume, or wants to offload bulk text work from the primary model to save context and cost.
license: MIT
compatibility: Requires Node.js 18+, the npm package `mistral-mcp` registered as an MCP server in the host, and a `MISTRAL_API_KEY` environment variable. Network access to api.mistral.ai is required.
metadata:
  author: Swih
  version: "1.0.0"
  repository: https://github.com/Swih/mistral-skill
  upstream: https://github.com/Swih/mistral-mcp
  npm: mistral-mcp
  mcp-server-name: mistral
  tags: ocr, audio, voxtral, codestral, fim, moderation, classification, embeddings, mistral, mcp
---

# mistral-mcp

This skill activates the [`mistral-mcp`](https://github.com/Swih/mistral-mcp) MCP server so the agent can route subtasks to Mistral AI while keeping the primary model for reasoning and orchestration.

## When to use which tool

| Situation | Tool | Why pick Mistral |
|---|---|---|
| User attaches a scanned PDF, photo of a document, or a multi-column page | `mistral_ocr` | Mistral OCR preserves layout, tables, and reading order. Vision LLMs lose structure on documents over two pages. |
| User attaches an audio file (`.mp3`, `.wav`, `.m4a`, `.ogg`) | `voxtral_transcribe` | No primary text model handles raw audio in-context. |
| User asks for spoken output | `voxtral_speak` | Returns binary audio. Pick a voice from the `mistral://voices` resource. |
| User asks for inline code completion at a cursor position (`<PRE>...<SUF>`) | `codestral_fim` | Codestral is trained specifically for fill-in-the-middle; sub-300 ms latency vs. chat-style edit round-trips. |
| Pipeline needs deterministic moderation scores at volume | `mistral_moderate` | Returns structured scores; 10-50× cheaper in tokens than a prompt-engineered moderator. |
| Pipeline needs labeled classification, zero- or few-shot, at volume | `mistral_classify` | Same reasoning as moderation. |
| Bulk extraction, summarization, simple translation at high volume | `mistral_chat` with `mistral-small-latest` or `open-mistral-7b` | Mistral's free Experiment tier offers 1B tokens per month. Reserve the primary model for reasoning. |
| User explicitly asks for embeddings inside an existing Mistral pipeline | `mistral_embed` | Use only when already using Mistral end-to-end. |
| Function-calling roundtrip with strict tool-choice control | `mistral_tool_call` | Supports `tool_choice: required` / specific function. |
| Long-running async batch over many records | `batch_create` + `batch_get` | Avoids loops over `mistral_chat` and respects rate limits. |

Do **not** route to Mistral when the task is reasoning-heavy, multi-step planning, or agentic tool use — keep that on the primary model.

## Setup

1. Install the MCP server globally:

   ```bash
   npm install -g mistral-mcp
   ```

2. Set the API key (BYOK — the skill never stores it):

   ```bash
   export MISTRAL_API_KEY="..."
   ```

   Get a key at <https://console.mistral.ai/>. The free Experiment tier provides 1B tokens per month.

3. Register the server with the host.

   **Claude Code:**

   ```bash
   claude mcp add mistral -- mistral-mcp
   ```

   **Hermes Agent** — add to `~/.hermes/config.yaml`:

   ```yaml
   mcp_servers:
     mistral:
       command: mistral-mcp
       env:
         MISTRAL_API_KEY: "${MISTRAL_API_KEY}"
       timeout: 120
       connect_timeout: 60
   ```

   **Cursor / Windsurf / Zed / Claude Desktop** — see <https://github.com/Swih/mistral-mcp#install>; pattern is the same `command + env` shape.

## Resources exposed by the server

Read these as MCP resources before tool calls when relevant:

- `mistral://models` — live catalog pulled from `GET /v1/models`. Use it to confirm a model id before passing it to a tool.
- `mistral://voices` — live catalog of Voxtral TTS voices.

## Pitfalls

- **Missing key.** If `MISTRAL_API_KEY` is not set, every call returns 401. Tell the user to set it; do not retry blindly.
- **Rate limits on the free tier.** For batches of more than ~100 items, prefer `batch_create` over a loop on `mistral_chat`.
- **OCR file size.** `mistral_ocr` accepts URLs and base64. For files over ~20 MB, upload via `files_upload` first and pass the file id.
- **FIM scope.** `codestral_fim` is for short prefix/suffix completion. For full-file rewrites, use `mistral_chat` with `codestral-latest` instead.
- **Voxtral language coverage.** Confirm the language is supported before transcription; check `mistral://models`.
- **Tool name discovery.** The 22 tool names are prefixed `mistral_*`, `voxtral_*`, `codestral_*`, `files_*`, or `batch_*`. List the server's tools at session start instead of guessing.

## Verification

Before using the skill, confirm it is active:

1. List MCP tools on the host and check that at least `mistral_chat`, `mistral_ocr`, `voxtral_transcribe`, and `codestral_fim` appear.
2. Read the `mistral://models` resource. It returns a JSON list pulled live from the Mistral API.
3. Smoke test: call `mistral_chat` with a one-line prompt and `mistral-small-latest`. A successful response confirms both the key and the transport.

If any of these steps fails, the skill is not active. Do not pretend the tools work — surface the failure to the user.

## Source and license

- Skill: <https://github.com/Swih/mistral-skill> (MIT)
- Underlying MCP server: <https://github.com/Swih/mistral-mcp> (MIT)

This skill is maintained by the same author as `mistral-mcp`. Contributions and bug reports welcome on either repository.
