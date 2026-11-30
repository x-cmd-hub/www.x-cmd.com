---
url: /mod/lms/chat.md
---
# x lms chat

Chat with LM Studio

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x lms chat request](#x-lms-chat-request) | Send a request |


### x lms chat request

Send a request


- **Usage**:

```sh
x lms chat request [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | The parameter content will be concatenated with spaces and sent to AI as a question |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--temperature`, `-t` |  | Control the diversity of model generated results, with a value greater than or equal to 0, when the temperature is higher, the model will be more random |
| `--seed` |  | Control the reproducibility of the job. Passing in the same seed and job parameters should produce the same results, but may differ in rare cases. If a seed is not specified, one will be generated for you. |
| `--maxtoken` |  | Control the maximum token length of the model response |
| `--jina` |  | Through jina reader, send the webpage content as context to AI |
| `--ddgo` |  | Send ddgo search content as context to AI |
| `--tldr` |  | Send tldr content as context to AI |
| `--eval` |  | Send the execution command results as context to AI |
| `-e` |  | Send the variable value as context to AI |
| `--file`, `-f` |  | Send file content as context to AI |
| `--kv` |  | Send key-value pairs as context to AI |
| `--session` |  | Specify session value |
| `--minion` |  | Specify minion file |
| `--history`, `-n` |  | Specify the number of history as context |
| `--model` |  | Specify AI model |
| `-p`, `--pipe` |  | Specify to get pipe content |
| `--tool`, `--allowed-tools` |  | Comma-separated list of tool names to allow (e.g. "writefile,writefile,shcmd") |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-P`, `--nopipe` | Specify not to get pipe content |
| `-c` | Confirm before sending the request content to AI |
| `--edit` | Edit the request content in the terminal |
| `--question` | Request content |
| `--reasoning` | Show AI's reasoning process |
| `--no-reasoning` | Do not show AI's reasoning process, default on |
| `--stream` | Use streaming output, default on |
| `--no-stream` | Do not use streaming output |
| `--require-question` | Disallow empty request content |
| `--start-with-repl` | Start in REPL mode before sending the request |
| `--end-with-repl` | Start in REPL mode after sending the request (default behavior in interactive mode) |
| `--start-without-repl` | Start without REPL mode before sending the request |
| `--end-without-repl` | End without REPL mode after sending the request |
| `--without-repl` | Do not start REPL mode |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x lms chat request request](#x-lms-chat-request-request) |  |


### x lms chat request request




- **Usage**:

```sh
x lms chat request request
```