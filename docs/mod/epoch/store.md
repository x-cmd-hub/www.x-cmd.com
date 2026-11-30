---
url: /mod/epoch/store.md
---
# x epoch store

Store-backed epoch file operations (write, read, is, rm); supports --store/--fp path overrides


::: info
Path resolution: --fp &lt;path&gt; overrides everything; otherwise &lt;--store&gt;/&lt;key&gt; with default --store=$___X_CMD_ROOT_DATA/epoch/store
:::

::: tip
Quick freshness check on a store file? Just `x epoch store --le 5m <key>` — omitting the subcmd defaults to is
:::

::: tip
Wrote metadata lines (e.g. key=v version=2)? `read` only takes line 1 (the epoch); use `cat` / `tail -n +2` / `awk` for the rest
:::

::: tip
Need millisecond precision? Add --real to write; the file becomes 1710000000.123; is detects the decimal and auto-uses millisecond precision
:::


## Examples

Example: Stamp build artifacts with the current epoch

```sh
x epoch store write build-artifacts
```

Example: Build artifacts are fresh if stamped within the last hour

```sh
x epoch store is --le 1h build-artifacts
```

Example: Read the build timestamp (comparable in scripts)

```sh
x epoch store read build-artifacts
```

Example: Clean up the build stamp (no error if missing)

```sh
x epoch store rm build-artifacts
```

Scenario: Package metadata + 7-day TTL check (full flow)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Scenario: Inspect the full file (including metadata lines) after writing

```sh
x epoch store write pkg-meta && cat "$(x epoch store which pkg-meta)"
```

Scenario: User cache dir timestamp + 1-day TTL check

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x epoch store write](#x-epoch-store-write) | Write the current epoch to &lt;store&gt;/&lt;key&gt; (line 1 = epoch, following lines = metadata) |
| [x epoch store read](#x-epoch-store-read) | Read and print &lt;store&gt;/&lt;key&gt; (only line 1, the epoch) |
| [x epoch store is](#x-epoch-store-is) | Check whether &lt;store&gt;/&lt;key&gt; is within a duration from now (--le and/or --ge required) |
| [x epoch store exist](#x-epoch-store-exist) | Check whether &lt;store&gt;/&lt;key&gt; exists (via store resolve; exit 0/1, no output) |
| [x epoch store rm](#x-epoch-store-rm) | Remove &lt;store&gt;/&lt;key&gt; (no error if the file is missing) |
| [x epoch store which](#x-epoch-store-which) | Print the resolved path of &lt;store&gt;/&lt;key&gt; (no file I/O, just path resolution) |


### x epoch store write

Write the current epoch to &lt;store&gt;/&lt;key&gt; (line 1 = epoch, following lines = metadata)


- **Examples**:

Example: Stamp build artifacts with the current epoch

```sh
x epoch store write build-artifacts
```

Example: Write in real format (is auto-detects millisecond precision)

```sh
x epoch store write --real build-artifacts
```

Example: Write epoch then append metadata lines; use --fp for user cache dir

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" k=v ver=2
```

- **Usage**:

```sh
x epoch store write [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--real` | Write fractional seconds (e.g. 1710000000.123); is auto-uses millisecond precision |
| `--store` &lt;dir&gt; | Override the store dir (default $___X_CMD_ROOT_DATA/epoch/store) |
| `--fp` &lt;path&gt; | Use an explicit full file path (overrides --store + &lt;key&gt;) |


### x epoch store read

Read and print &lt;store&gt;/&lt;key&gt; (only line 1, the epoch)


- **Examples**:

Example: Read the build artifacts timestamp

```sh
x epoch store read build-artifacts
```

Example: Use --fp for an explicit path in user cache dir

```sh
x epoch store read --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Usage**:

```sh
x epoch store read [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--store` &lt;dir&gt; | Override the store dir |
| `--fp` &lt;path&gt; | Use an explicit full file path |


### x epoch store is

Check whether &lt;store&gt;/&lt;key&gt; is within a duration from now (--le and/or --ge required)


- **Examples**:

Example: Build artifacts are fresh if stamped within the last hour

```sh
x epoch store is --le 1h build-artifacts
```

Example: Package metadata is between 1 and 5 minutes old

```sh
x epoch store is --le 5m --ge 1m pkg-meta
```

Example: Use --fp to check 1-day TTL on user cache dir

```sh
x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

Example: Cache exists but is over 1 hour old — needs regeneration

```sh
x epoch store is --ge 1h build-artifacts
```

- **Usage**:

```sh
x epoch store is [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--le`, `--in` &lt;duration&gt; | Upper bound: must be within this duration from now (required unless --ge given); --in is a synonym |
| `--ge` &lt;duration&gt; | Lower bound: must be at least this duration old (e.g. 1h = at least 1 hour ago) |
| `--store` &lt;dir&gt; | Override the store dir |
| `--fp` &lt;path&gt; | Use an explicit full file path (overrides --store + &lt;key&gt;) |


### x epoch store exist

Check whether &lt;store&gt;/&lt;key&gt; exists (via store resolve; exit 0/1, no output)


- **Examples**:

Example: Continue only if the cache file exists

```sh
x epoch store exist build-artifacts
```

Example: Cache exists and is over 1 hour old — needs regeneration

```sh
x epoch store exist build-artifacts && x epoch store is --ge 1h build-artifacts
```

- **Usage**:

```sh
x epoch store exist [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--store` &lt;dir&gt; | Override the store dir |
| `--fp` &lt;path&gt; | Use an explicit full file path |


### x epoch store rm

Remove &lt;store&gt;/&lt;key&gt; (no error if the file is missing)


- **Examples**:

Example: Clean up the build stamp (no error if missing)

```sh
x epoch store rm build-artifacts
```

Example: Use --fp to remove an explicit path in user cache dir

```sh
x epoch store rm --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Usage**:

```sh
x epoch store rm [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--store` &lt;dir&gt; | Override the store dir |
| `--fp` &lt;path&gt; | Use an explicit full file path |


### x epoch store which

Print the resolved path of &lt;store&gt;/&lt;key&gt; (no file I/O, just path resolution)


- **Examples**:

Example: Print the full path of &lt;store&gt;/build-artifacts

```sh
x epoch store which build-artifacts
```

Example: Use --store to see the resolved path under a custom dir

```sh
x epoch store which --store /tmp/alt build-artifacts
```

Example: --fp just prints the explicit path in user cache dir

```sh
x epoch store which --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Usage**:

```sh
x epoch store which [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--store` &lt;dir&gt; | Override the store dir |
| `--fp` &lt;path&gt; | Use an explicit full file path |
