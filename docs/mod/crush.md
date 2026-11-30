---
url: /mod/crush.md
---
# x crush

crush is an AI-powered assistant built in Go by the Charm team, designed to assist developers with code analysis, LSP integration, and conversational interactions directly from the terminal.

It offers contextual code suggestions, explanations, and insights, making it a valuable tool for streamlining local development workflows.

Project: https://github.com/charmbracelet/crush


::: tip
The API keys set by x gemini and x openai are passed to crush via the environment variables OPENAI_API_KEY and GEMINI_API_KEY.
:::


## Examples

Run in interactive mode

```sh
x crush
```

Run with debug logging

```sh
x crush -d
```

Run with debug logging in a specific directory

```sh
x crush -d -c /path/to/project
```

Run a single non-interactive prompt

```sh
x crush run "Explain the use of context in Go"
```

Run in dangerous mode (auto-accept all permissions)

```sh
x crush -y
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x crush init](#x-crush-init) | Initialize crush module configuration through interactive prompts |
| [x crush cfg](#x-crush-cfg) | Manage configuration files and preferences related to the crush module |
| [x crush cur](#x-crush-cur) | Manage default values for the current crush session |


### x crush init

Initialize crush module configuration through interactive prompts


- **Usage**:

```sh
x crush init|--init
```

### x crush cfg

Manage configuration files and preferences related to the crush module



::: info
- proxy: Set up the network proxy for API requests
:::


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x crush cfg clear](#x-crush-cfg-clear) | Clear all session defaults and revert to config file defaults |
| [x crush cfg cat](#x-crush-cfg-cat) | Show all current session default values |
| [x crush cfg set](#x-crush-cfg-set) | Set default values for the current crush session used by the module |


### x crush cfg clear

Clear all session defaults and revert to config file defaults


- **Usage**:

```sh
x crush cfg|--cfg clear
```

### x crush cfg cat

Show all current session default values


- **Usage**:

```sh
x crush cfg|--cfg cat
```

### x crush cfg set

Set default values for the current crush session used by the module


- **Usage**:

```sh
x crush cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `proxy=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x crush cfg set proxy=](#x-crush-cfg-set-proxy) | set proxy |


### x crush cfg set proxy=

set proxy


- **Usage**:

```sh
x crush cfg|--cfg set proxy=
```

### x crush cur

Manage default values for the current crush session



::: info
- proxy: Set up the network proxy for API requests
:::


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x crush cur set](#x-crush-cur-set) | Set default values for the current crush session used by the module |


### x crush cur set

Set default values for the current crush session used by the module


- **Usage**:

```sh
x crush cur|--cur set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `proxy=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x crush cur set proxy=](#x-crush-cur-set-proxy) | set proxy |


### x crush cur set proxy=

set proxy


- **Usage**:

```sh
x crush cur|--cur set proxy=
```