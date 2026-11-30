---
url: /mod/agent/job.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> job

Manage long-term iterative tasks (create, execute, monitor, stop)


::: tip Job workflow explained:
1. run creates task, AI auto-generates execution plan and iterates
2. Each iteration AI executes one subtask, updates progress
3. Stops when all subtasks complete or max-iterations reached, generates DONE.md
4. Use status anytime to check progress, stop to force terminate



init, iter, and exec are internal implementations. Users create tasks through run.
:::

::: tip Job-id usage tips:
- Custom ID: `x agent run --job-id fix-bug-123 "Fix login"`
- Cross-command tracking: `run --job-id mytask` → `status --job-id mytask` → `stop --job-id mytask`
- Default ID: timestamp format, e.g. 260527_193035
:::

::: tip Output format choices:
- Default (tty): Interactive table with selectable actions
- --tsv: Tab-separated, good for CLI filtering `x agent job ls --active | grep error`
- --yml: YAML structured, good for AI parsing and scripting
- --csv: Comma-separated, compatible with Excel
:::


## Examples

Example: Create and run task, auto-iterate until completion

```sh
x agent run "Refactor authentication module"
```

Example: Specified job-id + iteration limit, easy to track

```sh
x agent run --job-id auth-fix --max-iterations 50 "Fix OAuth"
```

Example: YAML list of active tasks (AI-parseable)

```sh
x agent job ls --yml --active
```

Example: View complete task status (YAML with file list and running state)

```sh
x agent job status --job-id auth-fix --yml
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x agent job ls](#x-agent-job-ls) | List all tasks with multiple formats and filters |
| [x agent job status](#x-agent-job-status) | View detailed status of a single task (progress, iterations, files, running state).

Colored highlight in tty, pure structured data with --yml. |
| [x agent job run](#x-agent-job-run) | Run task using predefined agent config, auto-build prompt and execute. |
| [x agent job stop](#x-agent-job-stop) | Stop background process of specified task (task state is preserved) |
| [x agent job retry](#x-agent-job-retry) | Re-run an existing job, preserve description/config, clear old execution state |
| [x agent job rm](#x-agent-job-rm) | Remove the specified job directory (running jobs must be stopped first) |


### x agent job ls

List all tasks with multiple formats and filters


- **Examples**:

Example: Interactive select in terminal, TSV otherwise

```sh
x agent job ls
```

Example: YAML list of active tasks (AI-readable)

```sh
x agent job ls --active --yml
```

Example: CSV export of completed tasks

```sh
x agent job ls --completed --csv > done.csv
```

Example: YAML list of failed tasks

```sh
x agent job ls --failed --yml
```

Example: View tasks in custom directory

```sh
x agent job ls --job-dir ~/custom-jobs
```

- **Usage**:

```sh
x agent job ls [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--job-dir` |  | Specify parent directory for jobs (default ~/.x-cmd/data/agent/job/) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--active` | Show only active tasks (has PLAN.md but no DONE.md) |
| `--completed` | Show only completed tasks (has DONE.md) |
| `--failed` | Show only failed tasks (ERROR.md exists or non-zero exit code) |
| `--csv` | CSV format (suitable for Excel import) |
| `--tsv` | TSV format (default for non-tty, good for piping) |
| `--yml` | YAML format (structured, good for AI parsing and scripting) |
| `--app` | Interactive app mode (tty default, clickable view/delete) |


### x agent job status

View detailed status of a single task (progress, iterations, files, running state).

Colored highlight in tty, pure structured data with --yml.



::: tip Status output fields:
- job/jobdir: Task ID and full directory path
- status: Task state (active/completed/failed/interrupted/unknown)
- running: Whether background process is alive (via worker isalive)
- progress: Completion percentage and TODO progress
- iteration: Current / maximum iterations
- ai: AI status, work type, exit signal, recommendation
- stats: Files modified, test status, response count
- time: Creation and update timestamps
- core_files: Core file list (AGENTS.md, PLAN.md, DONE.md, SUMMARY.md, ERROR.md, etc.)
- response_files: Historical iteration response files

--yml stable fields: job_id, job_dir, status, exit_code, done, error_type, error_summary, summary_file, done_file, error_file, iter, max_iterations, progress, started_at, updated_at, completed_at, description status values: COMPLETE &#124; FAILED &#124; RUNNING &#124; INTERRUPTED &#124; PENDING
:::


- **Examples**:

Example: View most recent task status (colored)

```sh
x agent job status
```

Example: Specified job-id, YAML output (AI-parseable)

```sh
x agent job status --job-id mytask --yml
```

Example: View by directory path

```sh
x agent job status --job-dir ~/.x-cmd/data/agent/job/260527_193035
```

Example: Get status and summarize via AI

```sh
x agent job status --yml | x agent request --pipe "Summarize this task"
```

Example: LLM-optimized format with reading guide and DONE.md content

```sh
x agent job status --llms
```

- **Usage**:

```sh
x agent job status [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Task directory path (positional, alternative to --job-dir) |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--job-dir` |  | Specify task directory path |
| `--job-id` |  | Specify job ID (most convenient, no need for full path) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | Force pure YAML output (no colors, structured, AI-friendly) |
| `--llms` | LLM-optimized output (reading guide + YAML data + auto-embedded DONE.md) |


### x agent job run

Run task using predefined agent config, auto-build prompt and execute.



::: tip Shortcut alias: `x agent run` is equivalent to `x agent job run`
See `x agent run --help` for full parameters and examples
:::


- **Usage**:

```sh
x agent job run
```

### x agent job stop

Stop background process of specified task (task state is preserved)


- **Examples**:

Example: Stop specified job

```sh
x agent job stop --job-id job-260527_193035
```

Example: Stop first running job

```sh
x agent job stop --job-id $(x agent ps | head -1)
```

- **Usage**:

```sh
x agent job stop [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--job-id` |  | Job ID to stop |


### x agent job retry

Re-run an existing job, preserve description/config, clear old execution state


- **Examples**:

Example: Retry existing job my-task

```sh
x agent job retry --job-id my-task
```

Example: Retry while keeping the existing plan

```sh
x agent job retry --job-id my-task --keep-plan
```

- **Usage**:

```sh
x agent job retry [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--job-id` |  | Job ID to retry (must already exist) |
| `--job-dir` |  | Specify parent directory for jobs |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--keep-plan` | Keep existing PLAN.md, do not regenerate |
| `--max-iterations` | Maximum iterations for the retry |
| `--harness` | Specify AI harness |


### x agent job rm

Remove the specified job directory (running jobs must be stopped first)


- **Examples**:

Example: Remove job my-task

```sh
x agent job rm --job-id my-task
```

- **Usage**:

```sh
x agent job rm [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--job-id` |  | Job ID to remove |
| `--job-dir` |  | Specify parent directory for jobs |
