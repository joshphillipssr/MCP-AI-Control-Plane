# Architecture Overview

## Intent

This architecture defines an **AI control plane**, not an execution platform.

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

### Execution Layer (Out of Scope)

Actual execution is handled by:

- Existing automation scripts
- CI/CD pipelines
- Human-approved workflows

This separation ensures MCP remains a control plane, not a privileged runtime.
