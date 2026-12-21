# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
npm install

# Run all tests
npm test

# Validate skills/**/SKILL.md frontmatter (also run in CI)
npm run validate:frontmatter

# Add MCP server to Claude Code (local dev)
claude mcp add --transport stdio jellyfish-mcp -- node /ABSOLUTE/PATH/TO/jellyfish-mcp/server/index.js
```

`npm test` runs `node --test tests/test_server.js` with Node's built-in test runner (`node:test`). No lint command is configured. See `DEVELOPMENT.md` for contributor setup.

## Architecture

This is an MCP (Model Context Protocol) server that wraps the Jellyfish Engineering Management Platform API, exposing its tools to AI clients (Claude Code, Claude Desktop, Cursor, VSCode).

**Request flow**: MCP client → `server/index.js` → `ApiToolRegistry.lookup` → `tool.call()` (`server/tools.js`) → `api_generic` in `server/api.js` → Jellyfish API → result encoded to TOON in `index.js` → optional `server/sanitizer.js` check (PromptGuard) of the encoded text → response

### Key modules

- **`server/index.js`** — Entry point. Initializes `StdioServerTransport`, registers handlers for `ListToolsRequest`, `CallToolRequest`, `ListResourcesRequest`, `ReadResourceRequest`. Dispatches calls to `ApiToolRegistry`; a small fallback `switch` in the same handler covers the one local tool (`get_current_date`).
- **`server/tools.js`** — Defines `ApiTool` (wraps a single tool backed by an API endpoint) and `ApiToolRegistry` (name → tool lookup for dynamic dispatch). All new tools should use this pattern.
- **`server/api.js`** — HTTP client for all Jellyfish API endpoints. Auth via `JELLYFISH_API_TOKEN` env var; base URL defaults to `https://app.jellyfish.co`. Tools go through the shared `api_generic(endpoint, params, toolName)`; the only other helpers fetch the API schema and endpoint list. Requests carry an `X-Jellyfish-MCP-Meta` header built by `server/meta.js` (with `mcp_context.js` and `process.js`).
- **`server/sanitizer.js`** — Optional PromptGuard 2 integration to detect prompt injection in API responses. Off by default; enabled when `HUGGINGFACE_API_TOKEN` is set.
- **`server/instructions.js`** — Static LLM guidance injected as server instructions (Jellyfish glossary, data model context, tool composition patterns).

### Adding or changing tools

Define tools as `ApiTool` entries in `tools.js` (the registry picks them up); do not extend the `switch` in `index.js`. An `ApiTool` takes an `endpoint` for the standard path, or a custom `call` when the URL needs path parameters. Optional `responseNote` and `conditionalNotes` attach notes to successful responses; tools that override `call` skip them. Tool descriptions in `manifest.json` (Claude Desktop extension) are kept in sync with `tools.js` by hand.

### Skills

`skills/` holds agent skills shipped with the repo, each a folder with a `SKILL.md`. `scripts/validate-skill-frontmatter.js` checks their frontmatter.

### Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `JELLYFISH_API_TOKEN` | Yes | Jellyfish API auth |
| `JELLYFISH_API_BASE_URL` | No | Defaults to `https://app.jellyfish.co` |
| `HUGGINGFACE_API_TOKEN` | No | Enables PromptGuard injection detection |
| `MODEL_AVAILABILITY` | No | Set to `'true'` to soft-fail when PromptGuard is unavailable |
| `MODEL_TIMEOUT` | No | PromptGuard timeout in seconds (default: 10) |

### Resources

One MCP resource is exposed: `schema://api` — returns the full Jellyfish API schema (YAML fetched from server, returned as JSON).
