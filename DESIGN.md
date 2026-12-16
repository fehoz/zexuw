# zexuw design notes

These design notes explain why zexuw keeps its index unused report sorted, small and free of runtime dependencies.

Goals: index unused for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NULL comparisons need IS NULL, not =, so the parser treats that case explicitly.
