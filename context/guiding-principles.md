# Guiding Principles

## Safety Model

| Principle       | Enforcement           |
| --------------- | --------------------- |
| Least privilege | Tool-level access     |
| No shell access | MCP abstraction only  |
| Human approval  | Explicit action gates |
| Auditability    | Structured tool calls |

## Deployment Philosophy

### MCP Servers Are Control-Plane Services

They are:

- Not customer-facing websites
- Not "sites" under /opt/sites
- Not directly accessible without authentication

They are:

- First-class services behind Traefik
- Isolated per function
- Independently auditable
