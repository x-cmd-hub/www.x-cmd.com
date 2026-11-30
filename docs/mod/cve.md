---
url: /mod/cve.md
---
# x cve

The CVE command-line interface, powered by x-cmd, fetches CVE indexes from x-cmd/cve via curl.


::: tip x cve                          # browse / fzf over every cached CVE (newest first)
- **The 4 commands you'll actually use:**
  ```sh
  x cve info CVE-2024-0001       # look up by id (or `x cve 2024-0001`)
  x cve detail CVE-2024-0001     # pull the FULL upstream record (affected, CWE, references, ADP)
  x shodan cve CVE-2024-0001     # enrich with Shodan: EPSS, KEV, exploits, vendor advisories
  ```

  See &lt;https://x-cmd.com/mod/cve&gt; and &lt;https://x-cmd.com/mod/shodan/cve&gt;.
- No API key, no sudo, no background services. `x cve` is a thin shell module backed by per-year xz-compressed TSVs published daily at `github.com/x-cmd/cve/releases/download/data/`.
- **`x shodan cve` is worth the extra hop** when you need to know "is this exploitable, who's affected, what's the patch" — Shodan aggregates EPSS, KEV listing, exploit writeups, and vendor advisories that the upstream CVE record itself doesn't carry.
- Cache hit on the second call onward — current year refreshes every 1 day, older years stay cached 180 days.
- Shorthands: `x cve 2026` is `x cve year --tsv 2026`; `x cve 2026-9999` is `x cve info CVE-2026-9999`; `x cve 2026-05` is `x cve year 2026 | grep CVE-2026-05`.
- For the full upstream record (affected products, CWE, references, timeline, ADP), use `x cve detail CVE-YYYY-NNNN`.
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cve info](/mod/cve/info.md) | Look up one or more CVE records by id (slim per-year cache; quick fields only) |
| [x cve detail](/mod/cve/detail.md) | Fetch the FULL upstream record from CVEProject/cvelistV5 (affected products, CWE, references, metrics, timeline, ADP) |
| [x cve year](/mod/cve/year.md) | Browse CVEs published in a given year |
| [x cve recent](/mod/cve/recent.md) | Show the most recently published CVEs |
| [x cve ls](/mod/cve/ls.md) | Stream every cached CVE row. TTY → fzf picker; pipe → TSV. Auto-refreshes this year + last year if stale (&gt;1h). |
| [x cve fz](/mod/cve/fz.md) | Interactive fzf picker over every cached CVE |
| [x cve update](/mod/cve/update.md) | Refresh the local CVE cache (manifest + every year file) |
| [x cve data](/mod/cve/data.md) | Manage the local CVE cache; query its location, status, and base URL |
| [x cve repo](/mod/cve/repo.md) | Manage a full local clone of CVEProject/cvelistV5 (legacy) |
| [x cve --](/mod/cve/--.md) | `x cve info` shortcut — treat bare arg as a CVE id |
