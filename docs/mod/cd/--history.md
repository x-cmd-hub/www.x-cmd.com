---
url: /mod/cd/--history.md
---
# x cd --history

History management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cd --history ls](#x-cd-history-ls) | List all history paths |
| [x cd --history top](#x-cd-history-top) | Add the specified path to the top of the history |
| [x cd --history rm](#x-cd-history-rm) | Delete the specified path in the history |
| [x cd --history head](#x-cd-history-head) | Print the first few lines in the history to stdout |
| [x cd --history clear](#x-cd-history-clear) | Clear history |
| [x cd --history trim](#x-cd-history-trim) | Trim history, remove invalid path records |
| [x cd --history which](#x-cd-history-which) | Get the current location of the history file |


### x cd --history ls

List all history paths


- **Usage**:

```sh
x cd --history ls
```

### x cd --history top

Add the specified path to the top of the history


- **Usage**:

```sh
x cd --history top <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Directory path |


### x cd --history rm

Delete the specified path in the history


- **Usage**:

```sh
x cd --history rm <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | Directory path |


### x cd --history head

Print the first few lines in the history to stdout


- **Usage**:

```sh
x cd --history head <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Lines |


### x cd --history clear

Clear history


- **Usage**:

```sh
x cd --history clear
```

### x cd --history trim

Trim history, remove invalid path records


- **Usage**:

```sh
x cd --history trim
```

### x cd --history which

Get the current location of the history file


- **Usage**:

```sh
x cd --history which
```