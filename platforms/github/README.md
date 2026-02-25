# GitHub Platform

This document describes how GitHub fits into the AI control plane.

## Role in the Control Plane

GitHub is the first concrete platform integrated into the AI control plane.

It serves as the **source of truth for software delivery state**, not as an execution plane.

Within this architecture, GitHub is treated as an **observation and reasoning surface**.

---

## Why GitHub Comes First

GitHub is a natural starting point because it already contains:

- Source code
- Change history
- Issues and discussions
- CI/CD workflows

This makes it ideal for enabling AI systems to reason about:

- What has changed
- What is currently failing or blocked
- What risks may exist before deployment

---

## What GitHub Is Used For

Within the control plane, GitHub is used to:

- Read repository structure and metadata
- Inspect issues, pull requests, and workflows
- Provide historical and contextual signals for decision-making

GitHub is **not** used to execute actions directly.

---

## What GitHub Is Not Used For

The AI control plane does **not** use GitHub to:

- Execute infrastructure changes
- Run shell commands
- Escalate permissions
- Act as a deployment mechanism

All execution remains delegated to existing automation outside of MCP.

---

## Integration Boundary

GitHub access is mediated exclusively through the **GitHub MCP Server**.

This ensures:

- Explicit capability boundaries
- Structured, auditable access
- No direct credential exposure to AI systems

GitHub Spaces may be used to further scope what repositories and projects the AI can see.

---

## Remote vs Local GitHub MCP

**Remote GitHub MCP** is the canonical integration for this control plane:

- Hosted at `https://api.githubcopilot.com/mcp/`
- Uses **HTTP/SSE** with **OAuth2 or PAT** authentication
- Provides **remote-only toolsets** available only via the hosted endpoint

**Local GitHub MCP (stdio)** is sandbox / fallback only. If used, it requires a
client-side transport bridge and does not replace the remote endpoint.

Traefik does **not** proxy the GitHub remote MCP endpoint. Traefik is reserved
for **self-hosted MCP services** (future infra/platform servers).

---

## Upstream References

Use upstream GitHub MCP documentation for host integration and toolsets:

- Host integration overview: https://github.com/github/github-mcp-server/blob/main/docs/host-integration.md
- Codex installation guide: https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-codex.md
- Additional tools in Remote GitHub MCP Server: https://github.com/github/github-mcp-server#additional-tools-in-remote-github-mcp-server
