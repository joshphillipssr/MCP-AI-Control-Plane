# Traefik Integration

## MCP Servers Are Control-Plane Services

They are:

- Not customer-facing websites
- Not "sites" under /opt/sites
- Not directly accessible without authentication

They are:

- First-class services behind Traefik
- Isolated per function
- Independently auditable
