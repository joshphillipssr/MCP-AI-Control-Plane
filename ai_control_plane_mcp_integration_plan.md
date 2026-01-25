# AI Control Plane – MCP Integration Plan

## Purpose

This canvas captures the **complete planning state** for introducing Model Context Protocol (MCP) into the existing Traefik / VitePress / GitHub automation ecosystem.

Nothing in this document is implementation yet. This is the **design freeze** that all future repos, scripts, and deployments must align with.

---

## High‑Level Goal

> Build an AI control plane where models can **observe**, **reason**, **propose**, and **act** — without ever becoming privileged administrators.

AI must behave like a **junior operator with guardrails**, not a god-mode root user.

---

## Non‑Goals

- AI will not receive SSH access
- AI will not receive raw cloud or GitHub owner tokens
- AI will not directly execute shell commands
- AI will not bypass human approval for state‑changing actions

---

## Existing System (Baseline)

Current automation model:

``` text
GitHub Actions
  → Webhook (systemd)
      → update_site.sh
          → docker pull + restart
```

Key properties:

- Deterministic
- Auditable
- Least privilege
- Human‑designed automation paths only

**This model remains authoritative.**

MCP augments it — it does not replace it.

---

## Why MCP Is Being Introduced

MCP provides:

- Explicit tool boundaries for AI
- Deterministic, inspectable tool calls
- Model‑agnostic integration (Copilot, Claude, local LLMs)
- Capability‑based access instead of token sprawl

MCP is the **control plane interface**, not the execution engine.

---

## Core Concepts

### Model Context Protocol (MCP)

- A standardized way to expose tools and resources to AI models
- Tools are explicit, typed, and inspectable
- AI must request actions instead of acting implicitly

### GitHub Spaces

- Context scoping mechanism
- Defines **what repositories, projects, and issues an AI is allowed to reason about**
- Does not grant execution authority

### Key Distinction

| Concept | Responsibility        |
| ------- | --------------------- |
| Spaces  | What the AI can *see* |
| MCP     | What the AI can *do*  |

---

## Planned MCP Server Types

### 1. GitHub MCP Server

Purpose:

- Read GitHub state
- Reason about repos, issues, PRs, workflows

Initial capability set:

- Read‑only
- Search
- Metadata inspection

No write operations in Phase 1.

---

### 2. Infrastructure MCP Server (Future)

Purpose:

- Expose **safe, high‑level infrastructure observations and requests**

Example tools:

- get\_site\_status
- get\_recent\_logs (read‑only)
- diff\_deploy (what would change)
- request\_deploy (approval required)

This server **does not execute scripts directly**.

---

### 3. Platform MCP Servers (Future)

Examples:

- Microsoft (Graph, logs, security signals)
- Monitoring / observability platforms

All follow the same rules:

- Observe → propose → approve → act

---

## Deployment Philosophy

### MCP Servers Are Control‑Plane Services

They are:

- Not customer‑facing websites
- Not “sites” under /opt/sites
- Not directly accessible without authentication

They are:

- First‑class services behind Traefik
- Isolated per function
- Independently auditable

---

## Proposed Host Layout (Conceptual)

``` text
/opt/
  mcp/
    github/
      docker-compose.yml
      env/
      logs/

    infra/
      (future)
```

This mirrors the existing separation of:

- traefik
- sites
- webhook

---

## Authentication & Trust Model

Initial phase:

- Static bearer token
- Stored in deploy‑managed env files
- Routed through Traefik with auth middleware

Future phases:

- mTLS
- OIDC
- Per‑agent identity

---

## Safety Model

| Principle       | Enforcement           |
| --------------- | --------------------- |
| Least privilege | Tool‑level access     |
| No shell access | MCP abstraction only  |
| Human approval  | Explicit action gates |
| Auditability    | Structured tool calls |

---

## Phased Rollout Plan

### Phase 1 – Documentation & Design (current)

- Capture intent
- Freeze architecture
- Create canonical reference repo

### Phase 2 – GitHub MCP (Read‑Only)

- Deploy GitHub MCP behind Traefik
- Validate visibility and tooling
- No write access

### Phase 3 – AI Client Integration

- Connect Copilot / Claude / local agents
- Apply Spaces for context scoping

### Phase 4 – Infra MCP (Read‑Only)

- Surface status and logs safely

### Phase 5 – Approval‑Based Actions

- Controlled execution via existing scripts

---

## Success Criteria

- AI can explain system state accurately
- AI cannot mutate state without approval
- No new high‑privilege credentials exist
- Infrastructure behavior remains predictable

---

## Repo-Ready File Map (Planned)

This section defines how this canvas will be decomposed into a public GitHub repository. Each file below maps **directly** to sections above. Content should be moved, not reinvented.

``` text
mcp-ai-control-plane/
├── README.md
│   └─ High-level purpose, scope, and philosophy
│
├── context/
│   ├── vision.md
│   │   └─ From: Purpose, High-Level Goal
│   │
│   ├── non-goals.md
│   │   └─ From: Non-Goals
│   │
│   ├── guiding-principles.md
│   │   └─ From: Safety Model, Deployment Philosophy
│   │
│   └── threat-model.md
│       └─ From: Safety Model + future expansion
│
├── architecture/
│   ├── overview.md
│   │   └─ From: Why MCP Is Being Introduced, Core Concepts
│   │
│   ├── spaces-vs-mcp.md
│   │   └─ From: Key Distinction section
│   │
│   ├── mcp-server-types.md
│   │   └─ From: Planned MCP Server Types
│   │
│   └── approval-flows.md
│       └─ From: Phased Rollout + Safety Model
│
├── platforms/
│   ├── github/
│   │   ├── README.md
│   │   │   └─ GitHub as a platform in the control plane
│   │   │
│   │   └── github-mcp.md
│   │       └─ From: GitHub MCP Server section
│   │
│   └── microsoft/
│       └── README.md
│           └─ Placeholder for future Microsoft MCP work
│
├── infra-integration/
│   ├── traefik.md
│   │   └─ From: Deployment Philosophy + Host Layout
│   │
│   ├── auth-models.md
│   │   └─ From: Authentication & Trust Model
│   │
│   └── service-layout.md
│       └─ From: Proposed Host Layout
│
├── roadmap.md
│   └─ From: Phased Rollout Plan + Success Criteria
│
└── CONTRIBUTING.md
    └─ Philosophy for safe expansion (no raw power tools)
```

---

## Migration Rules

When moving content from this canvas into the repo:

1. **Move, don’t rewrite** – edits happen *after* migration
2. One canvas section → one markdown file
3. If new ideas emerge, they are added here first
4. This canvas remains the upstream design authority

---

## Deployment Repositories and Cross-References

This repository defines the **control-plane specification** for MCP-based AI systems.

Concrete, runnable deployments live in **separate deployment repositories**. This separation is intentional and required.

---

## Why Deployments Are Separate

Deployment repositories:

- Contain environment-specific configuration
- Evolve rapidly as tooling and hosts change
- Include operational details (Docker Compose, Traefik labels, env wiring)

Keeping deployments separate prevents:

- Pollution of architectural documentation with host-specific concerns
- Risky coupling between conceptual changes and operational changes
- Accidental leakage of secrets or assumptions into the spec

This repository remains stable by design. Deployment repositories are allowed to iterate.

---

## Canonical Deployment Repositories

The following deployment repositories implement this specification:

- **GitHub MCP Deployment**
  - Purpose: Deploy the GitHub MCP Server behind Traefik
  - Scope: Docker Compose, Traefik routing, authentication middleware, runbooks
  - Authority: Must conform to this specification

Future deployment repositories may include:

- Infrastructure MCP Deployment
- Microsoft MCP Deployment

---

## Documentation Cross-Reference Rules

To avoid duplication and drift:

- This repository defines *what* must exist and *why*
- Deployment repositories define *how* it is run on real systems

Documentation in this repository may reference deployment repositories for:

- Concrete examples
- Reference configurations
- Operational runbooks

Deployment repositories must **not** redefine architecture, principles, or safety guarantees.

---

## Change Management Rule

If a deployment requires behavior that is not described in this canvas:

1. Update this canvas first
2. Review the architectural impact
3. Only then update the deployment repository

This rule is mandatory.

---

## This Document Is Canonical

All future repos, scripts, and automation **must align with this plan**.

If reality diverges, **this document must be updated first**.
