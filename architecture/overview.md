# Architecture Overview

## Intent

This architecture defines an **AI control plane**, not an execution plane.

AI systems are treated as decision-support operators that interact with real systems through constrained, inspectable interfaces.

---

## Why MCP Is Being Introduced

MCP addresses systemic problems with current AI integrations:

- Implicit tool use
- Over-scoped credentials
- Non-auditable side effects
- Vendor-specific coupling

By introducing MCP, all AI interactions become:

- Explicit
- Deterministic
- Inspectable
- Model-agnostic

MCP is the **control plane interface**, not the execution engine.

---

## Core Components

### AI Agent

Responsible for:

- Reasoning over provided context
- Selecting appropriate tools
- Explaining decisions

The agent never holds raw credentials.

---

### MCP Servers

MCP servers expose narrowly scoped capabilities:

- Read-only state
- Structured proposals
- Approval-gated actions

Each MCP server represents a **capability domain**, not a platform.

---

### GitHub MCP Deployment Posture

Remote GitHub MCP is the **canonical** integration for this control plane:

- Hosted at `https://api.githubcopilot.com/mcp/`
- Accessed over **HTTP/SSE** with **OAuth2 or PAT** authentication
- Unlocks **remote-only toolsets** provided by GitHub

Local GitHub MCP (stdio) is a **sandbox / fallback** option only. If used, it
requires a client-side transport bridge and does not replace the remote
endpoint.

Traefik does **not** proxy the GitHub remote MCP endpoint. Traefik is reserved
for **self-hosted MCP services** (future infrastructure and platform servers)
that live behind the existing reverse proxy.

---

### Execution Plane (Out of Scope)

Actual execution is handled by:

- Existing automation scripts
- CI/CD pipelines
- Human-approved workflows

This separation ensures MCP remains a control plane, not a privileged runtime.
