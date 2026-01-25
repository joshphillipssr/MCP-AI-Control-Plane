# Threat Model

This document outlines the primary risk categories considered when designing the AI control plane.

It is intentionally conservative and will evolve as implementations mature.

---

## Threat Categories

### Over-Privileged AI

Risk:

- AI accumulates excessive permissions over time

Mitigation:

- Capability-scoped MCP servers
- No raw credentials
- Explicit approval flows

---

### Implicit Side Effects

Risk:

- AI actions cause state changes without clear intent

Mitigation:

- Structured tool calls
- Human-in-the-loop approval
- No direct execution rights

---

### Credential Leakage

Risk:

- Secrets exposed to AI systems

Mitigation:

- No secret material exposed via MCP
- Execution delegated to existing automation

---

### Audit Gaps

Risk:

- Inability to reconstruct why an action occurred

Mitigation:

- Deterministic tool inputs and outputs
- Clear proposal and approval records

---

## Living Document

This threat model will expand as new platforms and MCP servers are introduced.

All additions must preserve the core guarantees defined above.
