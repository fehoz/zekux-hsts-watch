# zekux-hsts-watch design notes

These design notes explain why zekux-hsts-watch keeps its hsts watch report sorted, small and free of runtime dependencies.

Goals: hsts watch for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A CORS preflight is only sent for non-simple methods or headers, so the parser treats that case explicitly.
