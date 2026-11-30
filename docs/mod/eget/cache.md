---
url: /mod/eget/cache.md
---
# x eget cache

Unified management of eget caches (raw archives + extracted snap binaries)


::: tip eget keeps two caches:
- `cache/<owner>--<repo>/<version>/<asset>` — raw downloaded archive, SHA-256 verified.
  - `snap/<owner>--<repo>/<version>/bin/<binary>` — extracted ready-to-run binary.

`snap` / `use` / `upgrade` all share the snap cache; `download` defaults to the archive cache.
:::

::: tip `clear` uses different policies: archive keeps N versions per repo (default 5); snap keeps only `.default-version` (the active binary).
The snap default version is protected by `clear` — to wipe it, use `rm <owner/repo>` or `purge`.
:::


## Examples

List all cache entries (with KIND / REPO / VERSION / BYTES columns)

```sh
x eget cache ls
```

Show path and size of the three caches (archive / snap / use list)

```sh
x eget cache info
```

Clear: archive keeps 5 versions per repo; snap keeps .default-version only

```sh
x eget cache clear 5
```

Remove a repo's archive + snap cache

```sh
x eget cache rm jqlang/jq
```

Remove by URL (equivalent to owner/repo)

```sh
x eget cache rm https://github.com/jqlang/jq
```

Purge everything (irreversible)

```sh
x eget cache purge
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x eget cache ls](#x-eget-cache-ls) | List archive + snap cache entries (TSV: KIND / REPO / VERSION / BYTES / PATH) |
| [x eget cache info](#x-eget-cache-info) | Show path and size of the three caches |
| [x eget cache clear](#x-eget-cache-clear) | Prune old versions (archive keeps N per repo, default 5; snap keeps .default-version) |
| [x eget cache purge](#x-eget-cache-purge) | Wipe both caches (irreversible) |
| [x eget cache rm](#x-eget-cache-rm) | Remove a single repo from both caches |


### x eget cache ls

List archive + snap cache entries (TSV: KIND / REPO / VERSION / BYTES / PATH)


- **Examples**:

List all cache entries

```sh
x eget cache ls
```

Show first few entries

```sh
x eget cache ls | head
```

- **Usage**:

```sh
x eget cache ls
```

### x eget cache info

Show path and size of the three caches


- **Examples**:

Show path and size of archive / snap / use list

```sh
x eget cache info
```

- **Usage**:

```sh
x eget cache info
```

### x eget cache clear

Prune old versions (archive keeps N per repo, default 5; snap keeps .default-version)


- **Examples**:

Clear: archive keeps 5 versions per repo; snap keeps .default-version only

```sh
x eget cache clear 5
```

Remove all archives, snap keeps .default-version only

```sh
x eget cache clear 0
```

- **Usage**:

```sh
x eget cache clear
```

### x eget cache purge

Wipe both caches (irreversible)


- **Examples**:

Purge everything (irreversible; next use/snap re-downloads)

```sh
x eget cache purge
```

- **Usage**:

```sh
x eget cache purge
```

### x eget cache rm

Remove a single repo from both caches


- **Examples**:

Remove by owner/repo

```sh
x eget cache rm jqlang/jq
```

Remove by URL (equivalent to owner/repo)

```sh
x eget cache rm https://github.com/jqlang/jq
```

- **Usage**:

```sh
x eget cache rm
```