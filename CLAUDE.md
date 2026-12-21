# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
npm install

# Run all tests
npm test

# Run a single test file directly
node --test tests/test_server.js

# Add MCP server to Claude Code (local dev)
claude mcp add --transport stdio jellyfish-mcp -- node /ABSOLUTE/PATH/TO/jellyfish-mcp/server/index.js
```

No lint command is configured. Tests use Node's built-in test runner (`node:test`).

## Architecture

This is an MCP (Model Context Protocol) server that wraps the Jellyfish Engineering Management Platform API, exposing ~78 tools for AI clients (Claude Code, Claude Desktop, Cursor, VSCode).

**Request flow**: MCP client → `server/index.js` → `ApiToolRegistry` (or legacy switch) → `server/api.js` → Jellyfish API → optional `server/sanitizer.js` (PromptGuard) → response

### Key modules

- **`server/index.js`** — Entry point. Initializes `StdioServerTransport`, registers handlers for `ListToolsRequest`, `CallToolRequest`, `ListResourcesRequest`, `ReadResourceRequest`. Dispatches calls to `ApiToolRegistry` for migrated tools; remaining tools use a legacy switch statement (line ~574).
- **`server/tools.js`** — Defines `ApiTool` (wraps a single tool backed by an API endpoint) and `ApiToolRegistry` (name → tool lookup for dynamic dispatch). All new tools should use this pattern.
- **`server/api.js`** — HTTP client for all Jellyfish API endpoints. Auth via `JELLYFISH_API_TOKEN` env var; base URL defaults to `https://app.jellyfish.co`. Functions are named `api_<category>_<action>`.
- **`server/sanitizer.js`** — Optional PromptGuard 2 integration to detect prompt injection in API responses. Off by default; enabled when `HUGGINGFACE_API_TOKEN` is set.
- **`server/instructions.js`** — Static LLM guidance injected as server instructions (Jellyfish glossary, data model context, tool composition patterns).

### Tool migration pattern

Tools are being migrated from the legacy `switch` in `index.js` to `ApiTool`/`ApiToolRegistry` in `tools.js`. When adding or modifying tools, use the `ApiTool` pattern in `tools.js` — do not extend the switch statement.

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
