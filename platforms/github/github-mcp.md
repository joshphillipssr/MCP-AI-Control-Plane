# GitHub MCP Server

This document specifies the GitHub MCP Server within the AI control plane.

## Purpose

The GitHub MCP Server exposes **explicit, read-only GitHub capabilities** to AI systems through the Model Context Protocol (MCP).

Its role is to enable safe, inspectable reasoning about software delivery state — not to perform actions or mutations.

Deployment implementation lives in `joshphillipssr/GitHub-MCP-Deployment`.

---

## Canonical Deployment (Remote)

**Remote GitHub MCP** is the canonical integration for this control plane:

- Hosted at `https://api.githubcopilot.com/mcp/`
- Uses **HTTP/SSE** transport with **OAuth2 or PAT** authentication
- Provides **remote-only toolsets** available only via the hosted endpoint

Traefik does **not** proxy the GitHub remote MCP endpoint.

---

## Local GitHub MCP (Fallback Only)

Local GitHub MCP runs over **stdio** and is intended for sandbox or constrained
environments only. If used, it requires a client-side transport bridge and does
not replace the remote endpoint.

Self-hosted MCP services (future infra/platform servers) sit **behind Traefik**.

---

## Scope of Responsibility

The GitHub MCP Server is responsible for **observation and analysis**, including:

- Reading repository structure and metadata
- Inspecting issues and pull requests
- Inspecting workflow runs and CI/CD status
- Supporting search across repositories, issues, and pull requests

All access is mediated through structured MCP tools.

---

## Initial Capability Set (Phase 2)

In the initial rollout, the GitHub MCP Server is strictly limited to:

- Read-only access
- Search
- Metadata inspection

No write, mutation, or side-effect-producing operations are permitted.

---

## Explicit Constraints

The GitHub MCP Server will **not**:

- Create, modify, or delete repositories
- Open, comment on, merge, or close pull requests
- Trigger or re-run workflows
- Modify permissions, secrets, or settings

These constraints are enforced by design, not by convention or policy.

## Deployment Repository

Operational deployment for the GitHub MCP Server lives in a separate repository:

- `joshphillipssr/GitHub-MCP-Deployment`

This specification repository defines *what* must exist and *why*.
The deployment repository defines *how* the remote GitHub MCP integration is
operationalized (host integration, authentication handling, and runbooks).

Any deployment change that requires behavior not described in this repository must be preceded by an update to the canonical design.

---

## Upstream References

Use upstream GitHub MCP documentation for host integration and toolsets:

- Host integration overview: https://github.com/github/github-mcp-server/blob/main/docs/host-integration.md
- Codex installation guide: https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-codex.md
- Additional tools in Remote GitHub MCP Server: https://github.com/github/github-mcp-server#additional-tools-in-remote-github-mcp-server

---

## Relationship to GitHub Spaces

GitHub Spaces define what GitHub context the AI can see.

The GitHub MCP Server defines what GitHub actions the AI can do.

Both mechanisms are required.

Neither mechanism replaces the other.

---

## Auditability and Safety

All interactions with GitHub via MCP:

- Are explicit tool calls
- Have structured inputs and outputs
- Can be logged, reviewed, and replayed

This ensures AI reasoning and behavior remains explainable after the fact.

---

## Evolution Path

Future capability expansion is intentionally conservative.

Additional capabilities may be considered only if they:

- Preserve read-before-write guarantees
- Maintain explicit human approval flows
- Do not collapse control-plane and execution responsibilities

Any expansion must align with the core principles defined elsewhere in this repository.
