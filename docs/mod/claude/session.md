---
url: /mod/claude/session.md
---
# x claude session

Manage local Claude Code sessions

## Examples

Launch the FZF app to interactively browse and manage local sessions (alias of `x claude sess fz`)

```sh
x claude sess
```

List sessions from all projects in TSV format

```sh
x claude sess ls -a -t
```

Preview removal of a session without actually deleting it

```sh
x claude sess rm --dry-run <sessionId>
```

Remove multiple specified local sessions

```sh
x claude sess rm <sessionId-1> <sessionId-n>
```

Preview a session in a concise, human-readable form

```sh
x claude sess preview <sessionId>
```

Extract specified session content to the default directory

```sh
x claude sess extract --session <sessionId>
```

Extract specified session content to ./out directory

```sh
x claude sess extract --session <sessionId> --output ./out
```

Export current project session data

```sh
x claude sess export
```

Export current project session data to backup.tar.gz file

```sh
x claude sess export -p . -o backup.tar.gz
```

Export current project session data and upload to hub

```sh
x claude sess export -o -
```

Import session data from backup.tar.gz to current project

```sh
x claude sess import backup.tar.gz
```

Import session data from backup.tar.gz to specified project

```sh
x claude sess import -p /path/to/project backup.tar.gz
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude session fz](#x-claude-session-fz) | Launch FZF app to interactively browse and manage local sessions |
| [x claude session ls](#x-claude-session-ls) | List locally stored sessions |
| [x claude session rm](#x-claude-session-rm) | Remove specified local sessions |
| [x claude session cat](#x-claude-session-cat) | Print conversation data of a specified session |
| [x claude session preview](#x-claude-session-preview) | Preview a session in a concise, human-readable form |
| [x claude session extract](#x-claude-session-extract) | Extract session content into a structured directory |
| [x claude session export](#x-claude-session-export) | Export project session data to backup file |
| [x claude session import](#x-claude-session-import) | Import session data from backup file to project |


### x claude session fz

Launch FZF app to interactively browse and manage local sessions


- **Usage**:

```sh
x claude session|sess fz
```

### x claude session ls

List locally stored sessions


- **Usage**:

```sh
x claude session|sess ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--all`, `-a` | List sessions from all projects |
| `--project`, `-p` | Only list sessions from the current project |
| `--csv`, `-c` | Output results in CSV format |
| `--tsv`, `-t` | Output results in TSV format |
| `--json`, `-j` | Output results in JSON format |


### x claude session rm

Remove specified local sessions


- **Usage**:

```sh
x claude session|sess rm [FLAGS] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | Session ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--forced`, `-f` | Force removal without confirmation |
| `--dry-run` | Show what would be removed without performing any deletion |


### x claude session cat

Print conversation data of a specified session


- **Usage**:

```sh
x claude session|sess cat [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Session ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--full` | Output the full conversation |
| `--part` | Output only the first and last interaction |
| `--csv`, `-c` | Output results in CSV format |
| `--tsv`, `-t` | Output results in TSV format |
| `--json`, `-j` | Output results in JSON format |


### x claude session preview

Preview a session in a concise, human-readable form


- **Usage**:

```sh
x claude session|sess preview [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Session ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--full` | Preview the full conversation |
| `--part` | Preview only the first and last interaction |


### x claude session extract

Extract session content into a structured directory


- **Usage**:

```sh
x claude session|sess extract [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--session` |  | Specify the session ID |
| `--output` |  | Specify the output directory path (optional) |


### x claude session export

Export project session data to backup file


- **Usage**:

```sh
x claude session|sess export [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Specify the project path to export |
| `-o`, `--output` |  | Specify output file path, use "-" to upload to hub |


### x claude session import

Import session data from backup file to project


- **Usage**:

```sh
x claude session|sess import [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Backup file path |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Specify the project path to import to |
| `-i`, `--input` |  | Specify input backup file path |
