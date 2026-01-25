# Non-Goals

This project is deliberately constrained. The following capabilities are **explicitly out of scope by design**, not by accident or lack of implementation.

These non-goals exist to preserve safety, predictability, and human accountability.

---

## Explicit Non-Goals

The AI control plane will **not**:

- Receive SSH access to any system
- Receive raw cloud, GitHub, or platform owner tokens
- Execute shell commands directly
- Bypass human approval for state-changing actions
- Manage, store, or rotate secrets or credentials
- Self-modify its own permissions, tools, or capability scope

---

## Out of Scope by Principle

The following are intentionally excluded even if they appear technically feasible:

- Fully autonomous remediation or deployment
- Direct infrastructure orchestration by AI
- AI-driven privilege escalation or role assignment
- Background or silent execution without explicit approval

---

## Rationale

These non-goals exist to prevent common and dangerous failure modes in AI-driven automation:

- Credential sprawl and leakage
- Unbounded blast radius
- Non-auditable or irreproducible actions
- Loss of human accountability

Any proposal that violates these constraints should be treated as a **design failure**, not an implementation gap.
