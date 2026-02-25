# Approval Flows

This document defines how AI-proposed actions move from suggestion to execution.

---

## Safety Model

| Principle | Enforcement |
| --- | --- |
| Least privilege | Tool-level access |
| No shell access | MCP abstraction only |
| Human approval | Explicit approval gates |
| Auditability | Structured tool calls |

---

## Hosting Notes (GitHub MCP)

- **Remote GitHub MCP** is canonical (HTTP/SSE + OAuth2 or PAT)
- **Local GitHub MCP (stdio)** is sandbox / fallback only
- **Traefik does not proxy** the GitHub remote endpoint
- **Self-hosted MCP servers** (future infra/platform) sit behind Traefik

---

## Standard Action Flow

1. **Observe**
   - AI reads state via MCP tools

2. **Propose**
   - AI explains an intended action
   - AI provides structured inputs

3. **Approve**
   - Human reviews the proposal
   - Approval is explicit and contextual

4. **Act**
   - Existing automation executes the action
   - AI does not perform execution itself

---

## Phased Rollout Alignment

### Phase 1 – Documentation & Design

- No execution
- Architecture and intent only

### Phase 2 – GitHub MCP (Read-Only)

- Observation only via **remote GitHub MCP**
- No proposals that mutate state

### Phase 3 – AI Client Integration

- Reasoning and explanation
- Context scoping via Spaces

### Phase 4 – Infra MCP (Read-Only)

- Operational visibility
- No execution

### Phase 5 – Approval-Based Actions

- Explicit approval gates
- Controlled execution via existing scripts

---

## Design Rule

> AI must never be both the proposer and the executor of a state change.

This separation is non-negotiable.
