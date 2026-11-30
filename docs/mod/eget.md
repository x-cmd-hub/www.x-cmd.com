---
url: /mod/eget.md
---
# x eget

Download and install pre-built binaries from GitHub/GitLab/Codeberg Releases (Inspired by zyedidia/eget); `x eget use <name>` installs to ~/.local/bin in one step, and for well-known projects a bare name (e.g. `x eget use jq`) is auto-completed to the source repo via the x install database; supports GHPROXY for accelerating GitHub downloads; on slow downloads, automatically reroutes through x-cmd's eget hosting (keeps it working in the China region).


::: tip
Pure shell reimplementation, 100% compatible with zyedidia/eget CLI (inactive). MIT License.
:::

::: tip
Recommended: `x eget use [owner/]<repo>` — downloads from the official Release and installs to ~/.local/bin (x-cmd automatically adds ~/.local/bin to PATH).
:::

::: tip Bare-name completion (e.g. `x eget use jq` → jqlang/jq) is powered by the x install database.
The database exists purely to map common project names to their source repos for convenience — it is **NOT a recommendation or security vetting** of the projects themselves. Judge trustworthiness before installing.

See https://x-cmd.com/install, or run `x i` for interactive browsing.

If you are the project author and want your project included in the database, see https://x-cmd.com/install/submit.
:::

::: tip Multi-forge support: GitHub, GitLab, Codeberg. Use short names gh:/gl:/cb: to specify.
e.g., x eget gl:owner/repo downloads from GitLab. Gitee not supported (requires login).
:::

::: tip
x eget downloads directly from the author's repo — all versions available on demand. x pkg is x-cmd's curated stable channel, only shipping vetted releases.
:::

::: tip
Developers package and publish to releases following naming conventions, users download instantly with x eget and run instantly with x eget snap.
:::

::: tip When a download hits speed issues (notably in the China region), x-cmd automatically reroutes through
its eget hosting to finish the download — a feature, not a config, with nothing to set up, so `x eget`

just works on any network. The switch reason is named in the log (e.g., `stalled (connection too slow)`);

disable with --no-mirror.
:::

::: tip Whether you use your own ghproxy or x-cmd's eget hosting above, only the asset download is rerouted —
api.github.com always stays direct. GitHub downloads are SHA-256 verified by default, with the digest

fetched straight from api.github.com and never through any hosting, so the checksum stays trustworthy and

can verify the hosted asset, guaranteeing download integrity and security. GitLab / Codeberg release APIs

have no digest field, so those links skip verification silently; use --no-verify to disable.
:::

::: tip How rate limits are avoided on api.github.com (60 req/hr unauthenticated). Token chain: `EGET_GITHUB_TOKEN` → `GITHUB_TOKEN`
→ `GH_TOKEN` → `gh auth token` — users with a configured `gh` CLI get the 5000/hr authenticated quota automatically, no env var

to export. If no token is available (or auth still rate-limits), we fall back to scraping the GitHub releases page HTML

(`expanded_assets/<tag>`) for asset links — that path is barely throttled. In practice you almost never hit a limit.

In CI / compliance scenarios, set `EGET_NO_GH_AUTH_TOKEN=1` to disable the `gh auth token` auto-lookup — only explicit

env vars are honored.
:::

::: info Env `___X_CMD_GHPROXY_ENDPOINT`: route slow GitHub downloads through a proxy. Applies only to github.com asset downloads — api.github.com and other forges (gitlab / codeberg) are unaffected.
Two endpoint shapes are auto-detected:
  - prefix:  `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com"`         =&gt; https://your-proxy.example.com/https://github.com/...
  - replace: `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com/github.com"` =&gt; https://your-proxy.example.com/github.com/...

Trailing slashes are normalized. Once set, both `x eget` and `x eget snap` are affected; download log prints `Using GHPROXY: ...`.
:::


## Examples

Install to ~/.local/bin (recommended)

```sh
x eget use fzf
```

Remove a use-installed binary

```sh
x eget unuse fzf
```

Download and run instantly, no PATH install (like npx)

```sh
x eget snap fzf -- --version
```

Browse all eget-installable packages indexed by x install (~800+)

```sh
x eget ls
```

List all releases of a repo

```sh
x eget ls fzf
```

Original eget: download default binary to current directory

```sh
x eget BurntSushi/ripgrep
```

Original eget: download to a specific directory

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

Original eget: download a specific version

```sh
x eget --tag v2.42.1 cli/cli
```

Original eget: cross-platform download

```sh
x eget --system linux/amd64 cli/cli
```

Original eget: download via URL

```sh
x eget https://github.com/x-cmd-build/rumdl/releases/tag/0.1.25
```

Original eget: download from GitLab using short name

```sh
x eget gl:owner/repo
```

Read release JSON from pipe, tag every asset with its fit label

```sh
< release.json x eget classify --tsv
```

Pipe asset JSON straight into classify; get fit list with sha256/sig attached

```sh
x eget asset owner/repo --json | x eget classify --json
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x eget download](/mod/eget/download.md) | Download and install binary — the default behavior; the subcmd can be omitted (`x eget <repo>`) |
| [x eget snap](/mod/eget/snap.md) | Download and run instantly without PATH install; like npx |
| [x eget use](/mod/eget/use.md) | Install binary to ~/.local/bin |
| [x eget unuse](/mod/eget/unuse.md) | Remove a use-installed binary |
| [x eget usels](/mod/eget/usels.md) | List all use-installed records (owner/repo and binary name), TSV with header |
| [x eget upgrade](/mod/eget/upgrade.md) | Refresh use-installed binaries to their latest release (snap cache means repeated 'use' won't auto-upgrade) |
| [x eget which](/mod/eget/which.md) | Find the full path of a snap-cached binary (no extract, no download — just returns the cached path) |
| [x eget ls](/mod/eget/ls.md) | Without args, list all eget-installable packages from the x install database; with a repo, list its releases or a specific release's artifacts |
| [x eget fit](/mod/eget/fit.md) | Per-slot best asset routing (platform/* + runtime/*) |
| [x eget assetfit](/mod/eget/assetfit.md) | Per-asset view — tag every asset with its fit label |
| [x eget lsasset](/mod/eget/lsasset.md) | Print a release's assets as unified JSON (no asset-selection pipeline) |
| [x eget resolve](/mod/eget/resolve.md) | Resolve best matching asset without downloading |
| [x eget lsassetmap](/mod/eget/lsassetmap.md) | Print each platform's best candidate as TSV (independent diagnostic — does not change download selection) |
| [x eget extract](/mod/eget/extract.md) | Extract binary from a local archive |
| [x eget cache](/mod/eget/cache.md) | Unified management of eget caches (raw archives + extracted snap binaries) |
| [x eget rate](/mod/eget/rate.md) | Show GitHub API rate limit |
| [x eget html](/mod/eget/html.md) | Scrape the GitHub releases page HTML for release info (fallback when the API is rate-limited) |
| [x eget detect-test](/mod/eget/detect-test.md) | Run scoring algorithm with verbose output, no download |
| [x eget detect-scoring2](/mod/eget/detect-scoring2.md) | Run BISCORING (bidirectional cross-platform scoring) — only counts assets designed for the target platform, rejects hard-conflict fallbacks |
| [x eget detect-orig](/mod/eget/detect-orig.md) | Run original tier-matching algorithm (zyedidia/eget style), no download |
| [x eget parse](/mod/eget/parse.md) | Read raw release JSON from stdin, emit per-asset rows (stdin-only operator) |
| [x eget classify](/mod/eget/classify.md) | Read release JSON from stdin, label every asset with its fit (stdin-only operator) |
