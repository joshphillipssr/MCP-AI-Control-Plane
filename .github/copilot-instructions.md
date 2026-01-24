# Copilot Instructions — MCP-AI-Control-Plane

## Project Overview

**Design authority repository** for introducing Model Context Protocol (MCP) into the Traefik/VitePress/GitHub automation ecosystem. This is NOT an implementation repo—it's the canonical architectural reference that all future MCP server implementations must align with.

**Core principle**: AI agents behave like junior operators with guardrails, never privileged administrators.

## Philosophy

**Observe → Reason → Propose → Approve → Act**

AI must request actions through explicit MCP tools, not execute directly. This repository defines what tools exist, their boundaries, and the approval workflows that govern them.

## Document Hierarchy

### Architecture Documents (Primary Reference)

- [architecture/overview.md](../architecture/overview.md): Why MCP, core concepts, integration model (in progress)
- [architecture/mcp-server-types.md](../architecture/mcp-server-types.md): Planned MCP server capabilities (GitHub, Infrastructure, Platform) (in progress)
- [architecture/approval-flows.md](../architecture/approval-flows.md): Safety model, phased rollout plan (in progress)
- [architecture/spaces-vs-mcp.md](../architecture/spaces-vs-mcp.md): Context scoping (Spaces) vs execution authority (MCP) (in progress)

### Context Documents (Guiding Principles)

- [context/vision.md](../context/vision.md): High-level goal, design freeze status
- [context/guiding-principles.md](../context/guiding-principles.md): Safety model table, deployment philosophy
- [context/non-goals.md](../context/non-goals.md): What AI will NEVER receive (SSH, raw tokens, shell access)
- [context/threat-model.md](../context/threat-model.md): Security enforcement boundaries

### Integration Specifications

- [infra-integration/service-layout.md](../infra-integration/service-layout.md): Host filesystem structure (`/opt/mcp/`)
- [infra-integration/traefik.md](../infra-integration/traefik.md): MCP servers as control-plane services, not sites
- [infra-integration/auth-models.md](../infra-integration/auth-models.md): Authentication evolution (bearer token → mTLS → OIDC)

### Platform-Specific Plans

- [platforms/github/github-mcp.md](../platforms/github/github-mcp.md): Phase 1 read-only GitHub tooling
- [platforms/microsoft/README.md](../platforms/microsoft/README.md): Future Graph/security integrations

## Critical Distinctions

### Spaces vs MCP
- **Spaces**: What AI can *see* (context scoping)
- **MCP**: What AI can *do* (execution authority)

Both are required. Spaces alone do not grant action capability.

### MCP Servers vs Sites
MCP servers are **control-plane services**, not customer-facing sites:
- Live under `/opt/mcp/`, not `/opt/sites/`
- Behind Traefik authentication middleware
- Independently auditable per function
- Never directly internet-accessible

### Existing Automation vs AI Actions
Current GitHub → Webhook → `update_site.sh` flow is **authoritative**.

MCP augments this with AI observability and approval gates—it does not replace deterministic automation.

## Phased Rollout

1. **Phase 1 (Current)**: Documentation & design freeze
2. **Phase 2**: GitHub MCP (read-only) deployed behind Traefik
3. **Phase 3**: AI client integration (Copilot/Claude) with Spaces scoping
4. **Phase 4**: Infrastructure MCP (read-only status/logs)
5. **Phase 5**: Approval-based actions via existing scripts

Each phase must validate safety model before advancing.

## Safety Model Enforcement

| Principle       | Enforcement           |
|-----------------|----------------------|
| Least privilege | Tool-level access    |
| No shell access | MCP abstraction only |
| Human approval  | Explicit action gates|
| Auditability    | Structured tool calls|

**Non-negotiable constraints**:
- AI will NEVER receive SSH access
- AI will NEVER receive raw cloud/GitHub owner tokens
- AI will NEVER directly execute shell commands
- AI will NEVER bypass human approval for state-changing actions

## MCP Server Capability Pattern

All MCP servers follow this design:

```
Read-Only Tools → Safe Observations → Approval-Gated Actions
```

Example (Infrastructure MCP):
- ✅ `get_site_status`: Reads deployment state
- ✅ `get_recent_logs`: Surfaces errors (read-only)
- ✅ `diff_deploy`: Shows what would change (dry-run)
- 🔒 `request_deploy`: Requires human approval before execution

MCP servers **never execute scripts directly**—they proxy approved requests to existing automation.

## Document Patterns

### Migration from Canvas
Per [CONTRIBUTING.md](../CONTRIBUTING.md):
1. Move, don't rewrite—edits happen after migration
2. One canvas section → one markdown file
3. New ideas added to canvas first
4. Canvas remains upstream design authority

### Status Indicators
- ✅ Implemented and validated
- 🚧 In progress
- 📋 Planned (documented but not started)
- 🔒 Approval-gated (requires human intervention)

## AI Agent Guidelines

- **This is a design repo**: Propose architecture changes, don't implement MCP servers here
- **Preserve safety model**: All edits must maintain least-privilege constraints
- **Reference existing patterns**: Link to Traefik-Deployment, VitePress-Template for integration examples
- **Document before building**: Update architecture docs before creating new MCP server types
- **Validate against non-goals**: If a proposal grants SSH/tokens/shell, it violates core principles
- **Follow phase order**: Don't design Phase 5 workflows before Phase 2 is validated

## Cross-Repository Context

This repository provides architectural guidance for:
- **Traefik-Deployment**: MCP servers deploy as control-plane services, not sites
- **VitePress-Template**: AI observes deployments, does not execute them
- **Context-Engineering**: Documents multi-repo MCP integration patterns

When proposing changes, validate against existing automation workflows documented in those repositories.

## Integration with Traefik Ecosystem

MCP servers reuse established patterns:
- Two-phase provisioning (root prep → deploy user)
- Environment variable sourcing from `~deploy/traefik.env`
- Traefik labels for routing and authentication
- Webhook-style approval gates for state changes

See [infra-integration/traefik.md](../infra-integration/traefik.md) and Traefik-Deployment `.github/copilot-instructions.md` for deployment mechanics.

## Success Criteria

Per [roadmap.md](../roadmap.md):
- ✅ AI can explain system state accurately
- ✅ AI cannot mutate state without approval
- ✅ No new high-privilege credentials exist
- ✅ Infrastructure behavior remains predictable

If a design change compromises any criterion, it must be rejected or redesigned.
