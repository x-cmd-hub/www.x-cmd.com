---
url: /mod/pwsh.md
---
# x pwsh

Invoke PowerShell from WSL2 or Git Bash terminals, providing all-in-one Windows management capabilities including system, process, and disk management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pwsh --repl](#x-pwsh-repl) | Enter PowerShell interaction mode |
| [x pwsh computer](#x-pwsh-computer) | Changing Computer Status |
| [x pwsh disk](#x-pwsh-disk) | Disk Management |
| [x pwsh ip](#x-pwsh-ip) | IP Address Management |
| [x pwsh log](#x-pwsh-log) | System Log Management |
| [x pwsh perf](#x-pwsh-perf) | Performance management |
| [x pwsh part](#x-pwsh-part) | Disk Partition Management |
| [x pwsh path](#x-pwsh-path) | System path management |
| [x pwsh ps](#x-pwsh-ps) | System process management |
| [x pwsh service](#x-pwsh-service) | System background service management |
| [x pwsh kill](#x-pwsh-kill) | Stop one or more running processes |
| [x pwsh lsof](#x-pwsh-lsof) | Get the computer information |
| [x pwsh admin](#x-pwsh-admin) | Using administrator identity |
| [x pwsh setup](#x-pwsh-setup) | Inject x-cmd into the PowerShell environment, It can only be used in the Git Bash environment |


### x pwsh --repl

Enter PowerShell interaction mode


- **Usage**:

```sh
x pwsh --repl
```

### x pwsh computer

Changing Computer Status


- **Usage**:

```sh
x pwsh computer
```

### x pwsh disk

Disk Management


- **Usage**:

```sh
x pwsh disk
```

### x pwsh ip

IP Address Management


- **Usage**:

```sh
x pwsh ip [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-c`, `--csv` | Display IP address data information in CSV data format |
| `-j`, `--json` | Display IP address data information in JSON data format |
| `-l`, `--list` | Display IP address data information in a list format |


### x pwsh log

System Log Management


- **Usage**:

```sh
x pwsh log
```

### x pwsh perf

Performance management


- **Usage**:

```sh
x pwsh perf
```

### x pwsh part

Disk Partition Management


- **Usage**:

```sh
x pwsh part
```

### x pwsh path

System path management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x pwsh path import](#x-pwsh-path-import) | Importing WSL2 subsystem path information |
| [x pwsh path ls](#x-pwsh-path-ls) | Listing disk partition data information |
| [x pwsh path gitbash](#x-pwsh-path-gitbash) | Get the bash.exe path of Git Bash |


### x pwsh path import

Importing WSL2 subsystem path information


- **Usage**:

```sh
x pwsh path import|import2wsl
```

### x pwsh path ls

Listing disk partition data information


- **Usage**:

```sh
x pwsh path ls
```

### x pwsh path gitbash

Get the bash.exe path of Git Bash


- **Usage**:

```sh
x pwsh path gitbash [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--unix` | Output path in Unix style |
| `--windows` | Output path in Windows style (default) |


### x pwsh ps

System process management


- **Usage**:

```sh
x pwsh ps
```

### x pwsh service

System background service management


- **Usage**:

```sh
x pwsh service
```

### x pwsh kill

Stop one or more running processes


- **Usage**:

```sh
x pwsh kill
```

### x pwsh lsof

Get the computer information


- **Usage**:

```sh
x pwsh lsof
```

### x pwsh admin

Using administrator identity


- **Usage**:

```sh
x pwsh admin
```

### x pwsh setup

Inject x-cmd into the PowerShell environment, It can only be used in the Git Bash environment


- **Usage**:

```sh
x pwsh setup|--setup
```