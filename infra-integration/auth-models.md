# Authentication and Trust Model

This document defines how access to MCP services is authenticated and trusted.

The goal is to enable AI systems to interact with real infrastructure **without introducing implicit trust or over-privileged identities**.

Operational authentication middleware configuration lives in the **Traefik-Deployment** repository. This document stays at the specification level.

---

## Core Principles

- Authentication is explicit and verifiable
- Trust is never implied by network location alone
- No MCP service is publicly accessible without authentication
- Authentication mechanisms must support auditing and revocation

---

## Remote GitHub MCP (Provider-Hosted)

Remote GitHub MCP is hosted by GitHub and uses the provider's authentication
model:

- **HTTP/SSE** transport
- **OAuth2** or **PAT** authentication
- Toolset scoping enforced by the hosted MCP service

Traefik is **not** in the request path for the GitHub remote endpoint.

---

## Self-Hosted MCP Services (Traefik-Enforced)

The phased authentication model below applies to self-hosted MCP services
fronted by Traefik.

### Phase 1: Static Bearer Token (Initial)

In the initial phase, MCP services are protected using a static bearer token.

### Characteristics

- Token is generated manually
- Stored in deploy-managed environment files
- Injected into MCP services via environment variables
- Validated by Traefik middleware before requests reach the service

### Why This Is Acceptable Initially

- Simple to reason about
- Easy to rotate
- Minimal operational complexity
- Suitable for low-agent-count experimentation

### Limitations

- Token represents a shared identity
- No per-agent attribution
- Requires careful handling to avoid leakage

This model is intentionally temporary.

---

### Phase 2: Mutual TLS (mTLS)

mTLS introduces strong, cryptographic identity between clients and MCP services.

### mTLS Characteristics

- Each client presents a certificate
- MCP services validate client certificates
- Trust is established at the transport layer

### Benefits

- Strong identity guarantees
- Resistant to token leakage
- Works well in service-to-service environments

### Considerations

- Certificate lifecycle management
- Increased operational complexity
- Requires careful CA handling

---

### Phase 3: OIDC / Identity-Based Access

OIDC-based authentication enables identity-aware access to MCP services.

### OIDC Characteristics

- Clients authenticate using identity providers
- Access can be scoped by role, agent, or purpose
- Supports fine-grained authorization decisions

### Advantages

- Per-agent identity and attribution
- Easier auditing and policy enforcement
- Aligns with enterprise identity models

---

### Per-Agent Identity (Future Direction)

Longer-term, MCP access should support **distinct identities per AI agent**.

This enables:

- Attribution of actions to specific agents
- Differentiation between human-driven and AI-driven requests
- Selective revocation without global impact

---

## Trust Boundary Enforcement

All authentication mechanisms for **self-hosted MCP services** are enforced at
the **Traefik boundary**.

MCP services themselves:

- Assume requests are authenticated
- Do not implement complex auth logic
- Focus on capability enforcement, not identity management

This keeps authentication centralized and consistent across services.

---

## Non-Goals

- MCP services will not perform user authentication flows
- MCP services will not store long-lived credentials
- Authentication will not be implicit based on network placement

---

## Design Rule

> Authentication establishes *who* is calling. MCP defines *what* they are allowed to do.

These concerns must remain separate.
