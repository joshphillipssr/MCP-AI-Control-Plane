# Contributing

## Philosophy for Safe Expansion

- Least privilege via tool-level access
- No shell access via MCP abstraction only
- Human approval via explicit action gates
- Auditability via structured tool calls

## Non-Goals

- AI will not receive SSH access
- AI will not receive raw cloud or GitHub owner tokens
- AI will not directly execute shell commands
- AI will not bypass human approval for state-changing actions

## Migration Rules

1. Move, don't rewrite - edits happen after migration
2. One canvas section -> one markdown file
3. If new ideas emerge, they are added here first
4. This canvas remains the upstream design authority
