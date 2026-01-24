# Authentication and Trust Model

Initial phase:

- Static bearer token
- Stored in deploy-managed env files
- Routed through Traefik with auth middleware

Future phases:

- mTLS
- OIDC
- Per-agent identity
