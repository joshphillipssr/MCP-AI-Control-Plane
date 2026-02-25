# MCP AI Control Plane

## Purpose

This repository defines the **AI control plane specification** for integrating the Model Context Protocol (MCP) into real infrastructure and platform automation.

It captures architectural intent, safety guarantees, and operating principles **before implementation**.

This repository is intentionally *not* a runnable system.

---

## High-Level Goal

Build an AI control plane where models can:

- Observe system state
- Reason over constrained context
- Propose actions in structured, inspectable ways
- Act **only** through explicit human approval and existing automation

AI must behave like a **junior operator with guardrails**, not a privileged administrator.

---

## What This Repository Is

- A canonical specification for MCP-based AI control planes
- A place to define *what* must exist and *why*
- A stable reference for safety, trust, and architectural boundaries

This repository changes deliberately and infrequently.

---

## What This Repository Is Not

- It is not a deployment repository
- It does not contain Docker Compose files or Traefik labels
- It does not include host-specific configuration
- It does not grant AI systems direct execution authority

---

## Deployments

Concrete, runnable deployments live in **separate repositories**.

These repositories implement this specification for real environments.

Deployments must conform to the spec, and changes flow:

planning_canvas.md → spec docs → deployments

### Canonical Deployments

- **GitHub MCP Deployment**
  - Repository: `joshphillipssr/GitHub-MCP-Deployment`
  - Scope: host integration, authentication handling, runbooks

Future deployment repositories may include:

- Infrastructure MCP Deployment
- Microsoft MCP Deployment

---

## Governing Rule

If a deployment requires behavior not described in this repository:

1. Update the specification here first
2. Review architectural and safety impact
3. Only then update the deployment repository

This rule is mandatory.

---

## Status

This repository defines a **stable architectural foundation**.

Implementation work happens downstream in deployment repositories.
