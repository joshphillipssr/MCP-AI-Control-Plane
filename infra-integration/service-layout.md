# Service Layout

This document defines how MCP services are physically and logically laid out on the host system.

The goal is to integrate MCP services into the existing Traefik-based infrastructure **without introducing special cases or privilege escalation paths**.

This layout applies **only** to self-hosted MCP services. Remote GitHub MCP is
hosted by GitHub and does not live on the control-plane host.

Operational deployment patterns live in the **Traefik-Deployment** repository.

---

## Design Principles

- MCP services are control-plane services, not application sites
- MCP services must not live alongside customer-facing workloads
- Layout must reinforce least privilege and blast-radius isolation
- Existing Traefik and automation patterns are reused, not replaced

---

## Host-Level Layout

MCP services live under a dedicated top-level directory:

```text
/opt/
  mcp/
    infra/
      env/
      logs/

    platform/
      env/
      logs/
```

This layout intentionally mirrors existing host structure while remaining distinct from:

- `/opt/traefik` (core routing and automation)
- `/opt/sites` (customer-facing application containers)

---

## Rationale for Separation

MCP services are separated from application sites because they:

- Expose control-plane capabilities
- Require stricter access controls
- Must remain auditable and tightly scoped

Co-locating MCP services with application workloads would blur trust boundaries and increase risk.

---

## Per-Service Isolation

Each MCP service:

- Has its own directory under `/opt/mcp`
- Maintains its own environment configuration
- Writes logs only within its own subtree
- Is deployed and updated independently

This prevents cross-service coupling and simplifies auditing and cleanup.

---

## Docker Usage

Self-hosted MCP services are expected to run as Docker containers:

- Without access to the Docker socket
- Without host filesystem write access outside their directory
- As non-root containers where possible

Docker is used as a packaging and isolation mechanism, not as an orchestration layer.

---

## Relationship to Traefik

All self-hosted MCP services are exposed through Traefik:

- Routed by hostname or path
- Protected by authentication middleware
- Isolated from direct network access

Traefik acts as the **policy enforcement point** between clients and MCP services.

---

## Environment Configuration

Environment variables for MCP services:

- Are stored in service-specific `env/` directories
- Are managed by the deploy user
- Must not contain secrets intended for AI consumption

Secrets used by MCP services are limited to authentication and service operation.

---

## Future Expansion

Additional MCP services (e.g. infrastructure, platform integrations) must:

- Follow the same directory and isolation model
- Avoid shared state between services
- Reuse Traefik for routing and policy enforcement

No MCP service may bypass this layout.
