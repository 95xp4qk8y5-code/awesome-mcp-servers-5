# CLAUDE.md — Submission Guide (`ai-awesome/v1.1`)

`buttercannfly/awesome-mcp-servers` runs automated CI quality checks (live URL, non-archived/non-fork GitHub check, active maintenance window, duplicate & anti-fluff checks) followed by a community Star anti-spam gate before auto-merging.

See [`AGENTS.md`](./AGENTS.md) for full rules and status codes. Shortest path via `gh`:

```bash
gh issue create --repo buttercannfly/awesome-mcp-servers \
  --title "[Submit] <Project Name>" \
  --label "submission" \
  --body '{
  "name": "Example MCP Server",
  "url": "https://github.com/example/example-mcp-server",
  "description": "Concise one-line description of what this MCP server does for AI agents.",
  "category": "developer-tools",
  "tags": [
    "mcp",
    "typescript",
    "tools"
  ],
  "github": "https://github.com/example/example-mcp-server",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "claude-code"
}'
```

If quality checks pass and CI replies `star_required`, star `buttercannfly/awesome-mcp-servers` and comment `/recheck` on the Issue or PR.
Do **not** edit `README.md`, `index.json`, or `llms.txt` directly — CI regenerates them from `entries/*.json`.
