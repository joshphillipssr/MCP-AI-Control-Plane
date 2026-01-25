# AI Agent Instructions — MCP-AI-Control-Plane

## Repository Purpose

This is a **design authority repository** that defines the MCP-based AI control plane specification. It's NOT an implementation repo—it defines *what* must exist and *why*. Actual deployments live in separate repositories.

**Canonical source of truth**: [planning_canvas.md](../../planning_canvas.md)

## Core Workflow Pattern

All changes follow this sequence:

1. Update [planning_canvas.md](../../planning_canvas.md) first
2. Migrate changes to specific markdown files in `architecture/`, `context/`, or `infra-integration/`
3. Never edit the detailed docs before updating the canvas

**Migration rule**: Move, don't rewrite. Edits happen after migration. See [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Project Architecture

### Document Hierarchy

```text
planning_canvas.md          # Design authority (update first)
├── context/               # Guiding principles
│   ├── vision.md          # High-level goal: AI as junior operator
│   ├── non-goals.md       # What AI will NEVER receive (SSH, tokens, shell)
│   ├── guiding-principles.md  # Safety model table
│   └── threat-model.md    # Security boundaries
├── architecture/          # Technical specifications
│   ├── overview.md        # Why MCP, core concepts
│   ├── mcp-server-types.md  # GitHub/Infra/Platform MCP servers
│   ├── approval-flows.md  # Observe→Reason→Propose→Approve→Act
│   └── spaces-vs-mcp.md   # Context scoping vs execution authority
├── infra-integration/     # Deployment patterns
│   ├── service-layout.md  # /opt/mcp/ filesystem structure
│   ├── traefik.md         # MCP servers as control-plane services
│   └── auth-models.md     # Bearer token → mTLS → OIDC evolution
└── platforms/             # Platform-specific specs
    ├── github/            # GitHub MCP (remote, read-only)
    └── microsoft/         # Future Graph/security integrations
```

### Cross-Repository Context

This repo defines specs. Related repositories:

- **Traefik-Deployment**: Reverse proxy and network setup
- **GitHub-MCP-Deployment**: Concrete GitHub MCP deployment (Docker, Traefik labels)
- **VitePress-Template**: Site deployment patterns
- **Context-Engineering**: Multi-repo architecture docs

## Key Architectural Concepts

### Remote vs Self-Hosted MCP

**Remote MCP** (GitHub Copilot's endpoint at `api.githubcopilot.com/mcp/`):

- Preferred when available (unlocks richer toolsets)
- Uses OAuth2/PAT + HTTP/SSE transport
- Does NOT sit behind Traefik—accessed directly

**Self-Hosted MCP** (future: infrastructure, platform integrations):

- Deployed under `/opt/mcp/` on VPS
- MUST sit behind Traefik for auth and routing
- Uses stdio transport (needs HTTP/SSE bridge) or native HTTP/SSE

### Spaces vs MCP

- **Spaces**: What AI can *see* (context scoping)
- **MCP**: What AI can *do* (execution authority)

Both are required. Conflating them violates the security model.

### MCP Servers vs Sites

MCP servers are **control-plane services**, not customer-facing sites:

- Live under `/opt/mcp/`, not `/opt/sites/` (self-hosted only)
- Behind Traefik authentication (self-hosted only)
- Independently auditable
- Never directly internet-accessible (self-hosted only)

## Phased Rollout

1. **Phase 1** (Current): Documentation & design freeze
2. **Phase 2**: GitHub MCP (remote, read-only)
3. **Phase 3**: AI client integration (Copilot/Claude/Codex) with Spaces
4. **Phase 4**: Infrastructure MCP (self-hosted, read-only status/logs)
5. **Phase 5**: Approval-based actions via existing scripts

**Critical**: Codex is the primary automation agent for documentation refactoring in this repo.

## Safety Model (Non-Negotiable)

| Principle       | Enforcement           |
|-----------------|-----------------------|
| Least privilege | Tool-level access     |
| No shell access | MCP abstraction only  |
| Human approval  | Explicit action gates |
| Auditability    | Structured tool calls |

**AI will NEVER**:

- Receive SSH access
- Receive raw cloud/GitHub owner tokens
- Execute shell commands directly
- Bypass human approval for state-changing actions

## Common Agent Tasks

### Proposing Architecture Changes

1. Read [planning_canvas.md](../../planning_canvas.md) to understand current state
2. Identify which section needs updating
3. Update canvas first, then migrate to specific markdown files
4. Validate against non-goals in [context/non-goals.md](../../context/non-goals.md)

### Adding New MCP Server Types

1. Update [planning_canvas.md](../../planning_canvas.md) with rationale
2. Add specification to [architecture/mcp-server-types.md](../../architecture/mcp-server-types.md)
3. Define approval flow in [architecture/approval-flows.md](../../architecture/approval-flows.md)
4. Ensure it preserves "Observe→Propose→Approve→Act" pattern

### Expanding Integration Patterns

1. Check if Traefik-Deployment repo patterns apply
2. Document in [infra-integration/](../../infra-integration/) as needed
3. Create deployment repo reference (don't implement here)

## Anti-Patterns to Avoid

- Implementing code in this repo (it's specs only)
- Editing detailed docs before updating planning_canvas.md
- Collapsing "control plane" and "execution plane" concepts
- Granting AI direct execution authority
- Creating "god" MCP servers with multiple unrelated capabilities

## Success Criteria

When evaluating changes, ask:

- ✅ Can AI explain system state accurately?
- ✅ Can AI mutate state without approval? (Answer must be NO)
- ✅ Do any new high-privilege credentials exist? (Answer must be NO)
- ✅ Does infrastructure behavior remain predictable?

## Common File Patterns

### Status Indicators in Docs

- ✅ Implemented and validated
- 🚧 In progress
- 📋 Planned (documented but not started)
- 🔒 Approval-gated (requires human intervention)

### Document Change Workflow

If proposing changes to this repository:

1. Update [planning_canvas.md](../../planning_canvas.md) first
2. Review architectural impact
3. Update specific markdown files
4. Ensure deployment repos (like GitHub-MCP-Deployment) remain aligned

## Agent Behavior Guidelines

- **This is a design repo**: Propose architecture changes, don't implement
- **Preserve safety model**: All edits must maintain least-privilege constraints
- **Reference existing patterns**: Link to Traefik-Deployment, VitePress-Template for integration examples
- **Document before building**: Update architecture docs before creating new MCP server types
- **Validate against non-goals**: If a proposal grants SSH/tokens/shell, it violates core principles
- **Follow phase order**: Don't design Phase 5 workflows before Phase 2 is validated
