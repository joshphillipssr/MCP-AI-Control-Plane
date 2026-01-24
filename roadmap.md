# Roadmap

## Phased Rollout Plan

### Phase 1 - Documentation & Design (current)

- Capture intent
- Freeze architecture
- Create canonical reference repo

### Phase 2 - GitHub MCP (Read-Only)

- Deploy GitHub MCP behind Traefik
- Validate visibility and tooling
- No write access

### Phase 3 - AI Client Integration

- Connect Copilot / Claude / local agents
- Apply Spaces for context scoping

### Phase 4 - Infra MCP (Read-Only)

- Surface status and logs safely

### Phase 5 - Approval-Based Actions

- Controlled execution via existing scripts

## Success Criteria

- AI can explain system state accurately
- AI cannot mutate state without approval
- No new high-privilege credentials exist
- Infrastructure behavior remains predictable
