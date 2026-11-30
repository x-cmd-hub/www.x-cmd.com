---
url: /mod/gh/anyrun.md
---
# x gh anyrun

Serverless script runner via GitHub Actions


::: info First step (once per repo): `x gh anyrun init -r <owner/repo>`
Uploads the workflow to the repo; you must do this before the first `run`.
:::

::: info Local scripts run by extension: `.sh` → bash, `.py` → python3, `.js`/`.ts` → bun.
Use `--` before inline commands. `run` waits and prints `output.log`; use `wait` only with a Run ID.

Re-run `init` after updating the workflow template.
:::

::: tip Handy for one-off jobs, outbound network checks, or scripts you prefer not to run locally.
Runner is ubuntu-latest with bash, python3, and bun; install anything else inside your script.
:::


## Examples

Example: One-time workflow setup for a repository

```sh
x gh anyrun init -r <owner/repo>
```

Example: Run an inline shell command and print output

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Example: Run a pipeline on a clean Ubuntu runner

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Example: Upload and run a local shell script

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Example: Run a local Python script with python3

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Example: Run a local TypeScript file with bun

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Scenario: Run using workflow on branch dev

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

Scenario: Wait for a detached run and print output

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh anyrun init](#x-gh-anyrun-init) | Initialize anyrun workflow in repository |
| [x gh anyrun run](#x-gh-anyrun-run) | Run a script on GitHub Actions |
| [x gh anyrun wait](#x-gh-anyrun-wait) | Wait for a workflow run to complete |


### x gh anyrun init

Initialize anyrun workflow in repository



::: info Uploads `.github/workflows/x-cmd-gh-anyrun.yml` to the target repository.
Each repository only needs this once; re-run `init` after updating the workflow template in x-cmd.
:::


- **Examples**:

Example: One-time setup for a repository

```sh
x gh anyrun init -r <owner/repo>
```

Example: Upload workflow to a specific branch

```sh
x gh anyrun init -r <owner/repo> --branch dev
```

Scenario: Re-upload after updating the anyrun workflow template

```sh
x gh anyrun init -r <owner/repo> --message "ci: refresh anyrun workflow"
```

- **Usage**:

```sh
x gh anyrun init
```

### x gh anyrun run

Run a script on GitHub Actions



::: info First step (once per repo): `x gh anyrun init -r <owner/repo>`
Required before the first `run` on that repository.
:::

::: info Local scripts run by extension: `.sh` → bash, `.py` → python3, `.js`/`.mjs`/`.cjs`/`.ts` → bun.
Use `--` before inline commands. `run` waits and prints `output.log`.
:::

::: tip Inline commands are saved as `inline-command.sh` on the runner and executed with bash.
If auto wait fails, note the printed Run ID and use `x gh anyrun wait -r <owner/repo> <run_id>`.
:::

::: tip
Runner is ubuntu-latest with bash, python3, and bun; install anything else inside your script.
:::


- **Examples**:

Example: Run an inline shell command

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Example: Inline command with quoted spaces (preserved end-to-end)

```sh
x gh anyrun run -r <owner/repo> -- 'echo "hello   world"'
```

Example: Run a pipeline on a clean Ubuntu runner

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Example: Upload and run a local shell script

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Example: Run a local Python script with python3

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Example: Run a local TypeScript file with bun

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Example: Run a local ESM JavaScript file with bun

```sh
x gh anyrun run -r <owner/repo> ./tool.mjs
```

Scenario: Use workflow from branch dev (after init on that branch)

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

- **Usage**:

```sh
x gh anyrun run <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | Inline command or local script file path. Use `--` to separate options from the command |


### x gh anyrun wait

Wait for a workflow run to complete



::: info Polls run status every 10 seconds until completed, then downloads `x-cmd-gh-anyrun-output`
and prints `output.log`. `run` already waits automatically; use `wait` for a detached run.
:::


- **Examples**:

Example: Wait for a run and print output

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

Scenario: List anyrun runs to find a run ID

```sh
x gh action run ll -r <owner/repo> --workflow x-cmd-gh-anyrun.yml
```

- **Usage**:

```sh
x gh anyrun wait <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (printed by `x gh anyrun run`, or obtain by `x gh action run ll`) |
