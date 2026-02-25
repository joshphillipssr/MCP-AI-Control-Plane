# Spaces vs MCP

## Purpose

This document clarifies the distinction between **GitHub Spaces** and **Model Context Protocol (MCP)**, which are often conflated but serve different roles in an AI control plane.

Understanding this separation is critical to designing safe, predictable AI systems.

---

## The Core Distinction

| Concept | Responsibility |
| --- | --- |
| Spaces | What the AI can **see** |
| MCP | What the AI can **do** |

Spaces = what the AI can see. MCP = what the AI can do.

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

## Deployment Posture (GitHub MCP)

- **Remote GitHub MCP** is canonical: HTTP/SSE transport with OAuth2 or PATs
- **Local GitHub MCP (stdio)** is sandbox / fallback only
- **Traefik does not proxy** the GitHub remote endpoint
- **Self-hosted MCP servers** (future infra/platform) sit behind Traefik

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
