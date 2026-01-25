# Spaces vs MCP

## Purpose

This document clarifies the distinction between **GitHub Spaces** and **Model Context Protocol (MCP)**, which are often conflated but serve different roles in an AI control plane.

Understanding this separation is critical to designing safe, predictable AI systems.

---

## The Core Distinction

| Concept | Responsibility          |
| ------  | --------------          |
| Spaces  | What the AI can **see** |
| MCP     | What the AI can **do**  |

Spaces constrain **context**.
MCP constrains **capability**.

---

## GitHub Spaces

Spaces define the *visibility boundary* for an AI.

They answer questions such as:

- Which repositories exist for the AI?
- Which issues, pull requests, and projects are in scope?
- What historical context may the AI reason over?

Spaces:

- Are declarative
- Do not execute actions
- Do not grant permissions

They exist to prevent accidental or inappropriate reasoning across unrelated systems.

---

## Model Context Protocol (MCP)

MCP defines the *action boundary* for an AI.

It exposes explicit, typed tools that the AI must request in order to:

- Read state
- Propose changes
- Request execution

MCP:

- Makes AI actions explicit
- Produces structured, auditable tool calls
- Replaces implicit integrations with controlled interfaces

---

## Why Both Are Required

Using only Spaces results in AI that can *think* but not *act*.

Using only MCP results in AI that can *act* but may reason over too much context.

A safe control plane requires **both**:

- Spaces to limit *knowledge*
- MCP to limit *power*

---

## Design Rule

> Context boundaries and capability boundaries must always be defined separately.

Violating this rule inevitably leads to over-privileged AI systems.

## MCP Server Types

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

### Initial Capability Set (Phase 1)

- Read‑only access
- Search
- Metadata inspection

### Explicit Constraints

- No write operations
- No repository mutations
- No permission changes

This server is designed for **situational awareness**, not execution.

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
