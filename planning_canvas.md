# AI Control Plane – MCP Integration Plan

## Purpose

This canvas captures the **up‑to‑date planning state** for introducing the Model Context Protocol (MCP) into the existing Traefik / VitePress / GitHub automation ecosystem.

This document is the **design authority** that all future repos, scripts, and deployments must align with.

---

## High‑Level Goal

> Build an AI control plane where models can **observe**, **reason**, **propose**, and **act** — under human‑approved guardrails and least‑privilege access.

AI must behave like a **junior operator with strict boundaries**, not a full admin.

---

## Non‑Goals

- AI will **not receive SSH access**
- AI will **not receive raw cloud owner tokens**
- AI will **not execute arbitrary shell commands**
- AI will **not bypass human approval for state‑changing actions**

---

## Why MCP Is Being Introduced

Model Context Protocol (MCP) is an **open standard** for connecting AI models to tools and data sources via discoverable, typed toolsets rather than opaque APIs. It enables:

- **Explicit tool boundaries** for AI
- Structured, inspectable action requests
- Capability‑based access instead of token sprawl
- Vendor‑agnostic integration across hosts, IDEs, and UIs

MCP functions as the **control‑plane interface**, not the execution engine.

---

## Core Concepts

### Model Context Protocol (MCP)

- Standardized way to expose tools and context to AI models
- Defines a client‑server protocol for tool discovery, invocation, and context exchange

### GitHub MCP Server

- Canonical MCP server implementation maintained by GitHub
- Provides rich tools around repositories, issues, pull requests, workflows, security insights, and more

### Remote vs Local Deployment

#### Remote GitHub MCP Server

- Hosted at `https://api.githubcopilot.com/mcp/`
- Uses HTTPS transport with OAuth2 / PAT authentication
- Provides *remote‑only toolsets* (e.g. advanced Copilot tools)
- Considered the **canonical GitHub MCP deployment** for this control plane

#### Local GitHub MCP Server

- Can be run via Docker or binary
- Intended for sandboxing or constrained environments
- Uses stdio transport and requires custom bridging for network exposure

## High-Level Architecture

The diagram below illustrates the intended control-plane shape.

- Remote GitHub MCP is accessed over **OAuth 2.0 + HTTP/SSE**.
- Future self-hosted MCP servers (infra, Microsoft, etc.) are expected to sit **behind Traefik** when deployed on your VPS.

```mermaid
flowchart LR
  subgraph "Local Runtime Environment"
    subgraph "Client Application (e.g., IDE / Agent Host)"
      CLIENTAPP[Application Runtime]
      CX["MCP Client (Self-hosted)" ]
      CY["MCP Client (GitHub Remote)" ]
      CZ["MCP Client (Other Remote)" ]
    end

    subgraph "VPS"
      TRAEFIK[Traefik Reverse Proxy]
      SELFHOSTEDMCP[Self-hosted MCP Server(s)]
    end
  end

  subgraph "Internet"
    GITHUBMCP[GitHub Remote MCP Server]
    OTHERMCP[Other Remote MCP Server]
  end

  CLIENTAPP --> CX
  CLIENTAPP --> CY
  CLIENTAPP --> CZ

  CX <-->|"HTTPS"| TRAEFIK
  TRAEFIK <-->|"HTTP/SSE"| SELFHOSTEDMCP

  CY <-->|"OAuth 2.0 + HTTP/SSE"| GITHUBMCP
  CZ <-->|"OAuth 2.0 + HTTP/SSE"| OTHERMCP
```

Traefik routing and reverse-proxy patterns for self-hosted services are implemented and documented in the **Traefik-Deployment** repository.

---

## Deployment Philosophy

MCP servers are **control‑plane services**, not customer‑facing applications.

They must:

- Operate behind authentication and routing controls
- Enforce least‑privilege access
- Remain auditable and inspectable
- Remain independent of site hosting under `/opt/sites`


Remote MCP is preferred where available to avoid custom transport layers and to unlock richer toolsets.


For remote GitHub MCP usage, Traefik does **not** proxy the GitHub MCP server itself. Instead, Traefik may be used to gate AI clients, approval workflows, or downstream automation paths that consume MCP-derived insights.

When self-hosting is possible (future MCP servers such as infrastructure or Microsoft), those MCP services will sit **behind the existing Traefik reverse proxy** that is implemented and documented in the Traefik-Deployment repository.

---

## Authentication & Trust Model

- **OAuth2** where supported (Copilot, IDE hosts)
- **Personal Access Tokens (PATs)** with least‑privilege scopes as fallback
- Tokens stored in deploy‑managed environment files
- Future expansion: OIDC, per‑agent identity

Remote MCP supports toolset scoping via headers and configuration, enabling fine‑grained access control.

---

## Safety Model

| Principle       |           Enforcement                |
|-----------------|--------------------------------------|
| Least privilege | Scoped MCP tokens                    |
| Human approval  | Explicit approval gates              |
| No shell access | MCP abstraction only                 |
| Auditability    | Structured tool calls + Traefik logs |

---

## Phased Rollout

### Phase 1 — Documentation & Design (current)

- Finalize architecture
- Establish canonical reference canvas

### Phase 2 — GitHub MCP (Remote, Read‑Only)

- Integrate with GitHub’s hosted MCP endpoint
- Validate read‑only visibility into repositories, issues, PRs, workflows
- Enable remote‑only toolsets where appropriate

### Phase 3 — AI Host Integration

- Connect Copilot, Claude, Codex, and other MCP hosts
- Apply Spaces for context scoping
- Use remote MCP as the authoritative GitHub interface
- Codex is the primary automation agent used to refactor and update documentation in this repository, operating strictly under the authority of this canvas

### Phase 4 — Infrastructure MCP (Read‑Only)

- Expose safe infrastructure observability
- Surface logs, status, and diffs

### Phase 5 — Approval‑Gated Actions

- Enable state‑changing operations only through explicit approval workflows

---

## Success Criteria

- AI can accurately explain system state
- AI cannot mutate state without approval
- No high‑privilege credentials are exposed
- Infrastructure behavior remains deterministic and auditable

---

## Repo‑Ready File Map

```text
mcp-ai-control-plane/
├── README.md
├── context/
│   ├── vision.md
│   ├── non-goals.md
│   ├── guiding-principles.md
│   └── threat-model.md
├── architecture/
│   ├── overview.md
│   ├── spaces-vs-mcp.md
│   ├── mcp-server-types.md
│   └── approval-flows.md
├── platforms/
│   ├── github/
│   │   ├── README.md
│   │   └── github-mcp.md
│   └── microsoft/
│       └── README.md
├── infra-integration/
│   ├── traefik.md
│   ├── auth-models.md
│   └── service-layout.md
├── roadmap.md
└── CONTRIBUTING.md
```

---

## Deployment Repositories and Cross‑References

This repository defines the **control‑plane specification**.

Concrete deployments live in **separate repositories** and must conform to this canvas.

- GitHub MCP Deployment (remote usage patterns)
- Future: Infrastructure MCP Deployment
- Future: Microsoft MCP Deployment

---

## Change Management Rule

If a deployment requires behavior not described here:

1. Update this canvas first
2. Review architectural impact
3. Only then update deployment repositories

---

## This Document Is Canonical

All future repos, scripts, and automation **must align with this plan**.

If reality diverges, **this document must be updated first**.
