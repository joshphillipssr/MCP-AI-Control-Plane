# Traefik Integration

This document defines how MCP services are integrated into the existing Traefik-based infrastructure.

Traefik acts as the **single policy enforcement point** between AI clients and
**self-hosted MCP services**.

Operational Traefik configuration lives in the **Traefik-Deployment** repository.
This document stays at the specification level.

---

## Role of Traefik in the Control Plane

Traefik is not merely a reverse proxy in this architecture.

It is responsible for enforcing:

- Network isolation
- Authentication and trust boundaries
- Consistent routing and exposure rules

All **self-hosted** MCP services rely on Traefik to prevent direct or implicit access.

---

## MCP Servers Are Control-Plane Services

MCP servers are treated differently from application sites when they are **self-hosted**.

They are not:

- customer-facing websites
- deployed under `/opt/sites`
- directly reachable on the network
- exposed without authentication

They are:

- First-class internal services
- Routed exclusively through Traefik
- Independently auditable and revocable

---

## Routing Model

Each MCP service is exposed via Traefik using a **dedicated routing rule**.

Typical patterns include:

- Dedicated subdomains (e.g. `infra-mcp.example.com`)
- Path-based routing where appropriate

Routing rules are explicit and minimal.

Wildcard or catch-all routing is explicitly discouraged.

---

## Authentication Enforcement

All authentication for **self-hosted MCP services** is enforced at the Traefik layer.

Traefik is responsible for:

- Validating bearer tokens
- Enforcing mTLS (when enabled)
- Integrating with identity-aware middleware in later phases

MCP services assume requests have already been authenticated.

They do not implement complex authentication logic themselves.

---

## Network Isolation

Self-hosted MCP services:

- Do not expose host ports directly
- Are attached only to internal Docker networks
- Are reachable only via Traefik

This prevents lateral access and reduces blast radius.

---

## Observability and Auditability

Traefik provides a centralized point for **self-hosted MCP services**:

- Request logging
- Access auditing
- Error inspection

This ensures all MCP access can be reviewed independently of the service implementation.

---

## Failure and Revocation Model

Because Traefik is the enforcement boundary:

- Access can be revoked without redeploying MCP services
- Misbehaving clients can be blocked centrally
- Policy changes do not require service code changes

This supports rapid response without expanding MCP service complexity.

---

## Design Rules

> No self-hosted MCP service may be exposed outside of Traefik.
> All authentication and routing policy must live at the Traefik layer.

Violating these rules undermines the control-plane security model.

### Exception: Remote GitHub MCP

**Remote MCP** refers to MCP servers hosted and managed by external providers (such as GitHub Copilot's MCP implementation), as opposed to **self-hosted MCP** servers that run on your own infrastructure.

When using **remote GitHub MCP** (the canonical GitHub integration for this control plane), the MCP server itself is hosted externally and does not sit behind Traefik. Access uses **HTTP/SSE** with **OAuth2 or PAT** authentication.

In this scenario:
- The external MCP server is accessed directly by AI clients (managed by the provider)
- Traefik may still be used to gate **approval workflows**, **downstream automation**, or **AI clients** that consume MCP-derived insights
- The security boundary shifts to the provider's authentication model (OAuth2, personal access tokens)

This exception applies **only** to externally-hosted MCP services where:
- The MCP server is provided as a managed service by a trusted third party (e.g., GitHub, Microsoft)
- Self-hosting would require duplicating functionality already available via the provider's API
- The provider's security model is deemed acceptable for the use case

**Self-hosted MCP services** (infrastructure, platform, or future Microsoft integrations) **must** remain behind Traefik as defined in the primary design rules above.
