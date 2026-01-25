# Guiding Principles

These principles govern all design, documentation, and implementation decisions in this repository.

---

## Safety Model

| Principle | Enforcement |
| --------- | ----------- |
| Least privilege | Tool-level access only |
| No shell access | MCP abstractions exclusively |
| Human approval | Explicit approval gates |
| Auditability | Structured, inspectable tool calls |

---

## Control Plane First

MCP servers are **control-plane services**, not execution engines.

They:

- Describe and expose capability
- Never perform privileged actions directly
- Delegate execution to existing automation

---

## Explicit Over Implicit

All AI interactions must be:

- Explicitly requested
- Explicitly scoped
- Explicitly logged

Implicit behavior is treated as a defect.

---

## Separation of Concerns

Key boundaries must always remain distinct:

- Context (Spaces) vs capability (MCP)
- Proposal vs execution
- Control plane vs execution plane

Collapsing these boundaries increases risk and undermines trust.

---

## Traefik as a Boundary

All MCP services are exposed through Traefik to enforce:

- Authentication
- Network isolation
- Consistent routing and policy

This mirrors existing production-grade service patterns.
