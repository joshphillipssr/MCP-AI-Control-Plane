# GitHub Platform

This document describes how GitHub fits into the AI control plane.

## Role in the Control Plane

GitHub is the first concrete platform integrated into the AI control plane.

It serves as the **source of truth for software delivery state**, not as an execution plane.

Within this architecture, GitHub is treated as an **observation and reasoning surface**.

---

## Why GitHub Comes First

GitHub is a natural starting point because it already contains:

- Source code
- Change history
- Issues and discussions
- CI/CD workflows

This makes it ideal for enabling AI systems to reason about:

- What has changed
- What is currently failing or blocked
- What risks may exist before deployment

---

## What GitHub Is Used For

Within the control plane, GitHub is used to:

- Read repository structure and metadata
- Inspect issues, pull requests, and workflows
- Provide historical and contextual signals for decision-making

GitHub is **not** used to execute actions directly.

---

## What GitHub Is Not Used For

The AI control plane does **not** use GitHub to:

- Execute infrastructure changes
- Run shell commands
- Escalate permissions
- Act as a deployment mechanism

All execution remains delegated to existing automation outside of MCP.

---

## Integration Boundary

GitHub access is mediated exclusively through the **GitHub MCP Server**.

This ensures:

- Explicit capability boundaries
- Structured, auditable access
- No direct credential exposure to AI systems

GitHub Spaces may be used to further scope what repositories and projects the AI can see.
