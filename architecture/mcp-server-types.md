# MCP Server Types

This document defines the categories of **Model Context Protocol (MCP) servers** used within the AI control plane.

Each MCP server represents a **capability boundary**, not a platform boundary. This distinction is intentional and critical for safety.

---

## Design Principle

> Each MCP server must represent a single, coherent capability domain.

MCP servers must **not** accumulate unrelated powers over time. Combining capabilities increases blast radius and undermines least‑privilege guarantees.

---

## 1. GitHub MCP Server

### GitHub MCP Purpose

The GitHub MCP server allows AI systems to **observe and reason about software delivery state**.

It is explicitly scoped to GitHub concepts and metadata.

### Responsibilities

- Read repository structure and metadata
- Inspect issues, pull requests, and workflows
- Support reasoning about code changes and CI/CD state

### Initial Capability Set (Phase 2)

- Read‑only access
- Search
- Metadata inspection

### Explicit Constraints

- No write operations
- No repository mutations
- No permission changes

This server is designed for **situational awareness**, not execution.

### Deployment Model

- **Remote GitHub MCP** is canonical (HTTP/SSE + OAuth2 or PAT)
- **Remote-only toolsets** are available only via the hosted endpoint
- **Local GitHub MCP (stdio)** is sandbox / fallback only
- **Traefik does not proxy** the GitHub remote endpoint

---

## 2. Infrastructure MCP Server (Future)

### Infra MCP Purpose

The Infrastructure MCP server allows AI systems to **observe and reason about operational state** without direct control over infrastructure.

### Example Tools

- `get_site_status`
- `get_recent_logs` (read‑only)
- `diff_deploy` (what would change if executed)
- `request_deploy` (approval required)

### Infra MCP Explicit Constraints

- The server never executes scripts directly
- All state‑changing actions require human approval
- Execution is delegated to existing automation
- Deployed **behind Traefik** as a self-hosted control-plane service

This preserves a strict separation between **control plane** and **execution plane**.

---

## 3. Platform MCP Servers (Future)

Platform‑specific MCP servers may be introduced to integrate additional systems.

Examples include:

- Microsoft platforms (Graph, audit logs, security signals)
- Monitoring and observability platforms

### Required Lifecycle

All platform MCP servers must follow the same interaction model:

> Observe → Propose → Approve → Act

No platform is exempt from this rule.

---

## Anti‑Patterns

The following patterns are explicitly discouraged:

- A single “god” MCP server with multiple unrelated capabilities
- MCP servers that both propose and execute changes
- Servers that expose raw credentials or shells

Violating these constraints defeats the purpose of MCP as a safety mechanism.
