# MCP Server Types

## Planned MCP Server Types

### 1. GitHub MCP Server

Purpose:

- Read GitHub state
- Reason about repos, issues, PRs, workflows

Initial capability set:

- Read-only
- Search
- Metadata inspection

No write operations in Phase 1.

### 2. Infrastructure MCP Server (Future)

Purpose:

- Expose safe, high-level infrastructure observations and requests

Example tools:

- get_site_status
- get_recent_logs (read-only)
- diff_deploy (what would change)
- request_deploy (approval required)

This server does not execute scripts directly.

### 3. Platform MCP Servers (Future)

Examples:

- Microsoft (Graph, logs, security signals)
- Monitoring / observability platforms

All follow the same rules:

- Observe -> propose -> approve -> act
