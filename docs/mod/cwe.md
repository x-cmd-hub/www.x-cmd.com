---
url: /mod/cwe.md
---
# x cwe

The CWE command-line interface, powered by x-cmd, fetches the MITRE CWE catalog via curl.


::: tip
- No API key needed. Data comes directly from the public MITRE CWE catalog.
- First call downloads `2000.csv.zip` (~640 KB) and caches it locally.
- Cached catalog rarely changes (30-day TTL); force a refresh with `x cwe update`.
- The catalog is large (969+ entries) — use `x cwe fz` for interactive browsing or `x cwe ls --tsv | grep <pattern>` to script.
- For the full upstream record (description, related weaknesses, mitigations, consequences, observed examples), use `x cwe info CWE-NNN`.
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cwe info](/mod/cwe/info.md) | Look up one or more CWE records by id (full description, related weaknesses, mitigations, consequences, etc.) |
| [x cwe ls](/mod/cwe/ls.md) | Stream every cached CWE row. TTY → fzf picker; pipe → TSV. Auto-refreshes if cache is stale (&gt;30 days). |
| [x cwe fz](/mod/cwe/fz.md) | Interactive fzf picker over every cached CWE |
| [x cwe update](/mod/cwe/update.md) | Refresh the local CWE cache from MITRE |
| [x cwe data](/mod/cwe/data.md) | Manage the local CWE cache; query its location, status, and base URL |
| [x cwe --](/mod/cwe/--.md) | `x cwe info` shortcut — treat bare arg as a CWE id |
