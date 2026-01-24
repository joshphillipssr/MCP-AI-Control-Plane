# Service Layout

## Proposed Host Layout (Conceptual)

``` text
/opt/
  mcp/
    github/
      docker-compose.yml
      env/
      logs/

    infra/
      (future)
```

This mirrors the existing separation of:

- traefik
- sites
- webhook
