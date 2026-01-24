# Architecture Overview

## Why MCP Is Being Introduced

MCP provides:

- Explicit tool boundaries for AI
- Deterministic, inspectable tool calls
- Model-agnostic integration (Copilot, Claude, local LLMs)
- Capability-based access instead of token sprawl

MCP is the control plane interface, not the execution engine.

## Core Concepts

### Model Context Protocol (MCP)

- A standardized way to expose tools and resources to AI models
- Tools are explicit, typed, and inspectable
- AI must request actions instead of acting implicitly

### GitHub Spaces

- Context scoping mechanism
- Defines what repositories, projects, and issues an AI is allowed to reason about
- Does not grant execution authority
