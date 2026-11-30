---
url: /mod/ollama.md
---
# x ollama

The command-line client tool for Ollama, an open-source framework for running large language models locally.

## Examples

Interactive UI to view and download remote models

```sh
x ollama la
```

View locally downloaded models

```sh
x ollama ls
```

Translate the file content into Chinese (using alias)

```sh
@o --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Chatting based on Wikipedia content on CentOS

```sh
x wkp extract CentOS | @o
```

Translate the content of the file into Chinese

```sh
x ollama chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Install ollama

```sh
x ollama install
```

Download mistral model

```sh
x ollama pull mistral
```
## Introduction

x ollama module is a command-line client tool for Ollama, an open-source framework for deploying large language models locally, driven by x-cmd and implemented primarily using Posix Shell, AWK and Curl.

## Usage

```sh
x ollama [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--help`, `-h` | help for ollama |
| `--version`, `-v` | Show version information |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ollama init](/mod/ollama/init.md) | Initialize the configuration using interactive mode |
| [x ollama --cfg](/mod/ollama/--cfg.md) | Manage config of model |
| [x ollama chat](/mod/ollama/chat.md) | chat with model |
| [x ollama install](/mod/ollama/install.md) | Install ollama |
| [x ollama uninstall](/mod/ollama/uninstall.md) | Uninstall ollama |
| [x ollama serve](/mod/ollama/serve.md) | Start ollama |
| [x ollama create](/mod/ollama/create.md) | Create a model from a Modelfile |
| [x ollama la](/mod/ollama/la.md) | Interactive UI for viewing and manage remote models |
| [x ollama show](/mod/ollama/show.md) | Show information for a model |
| [x ollama run](/mod/ollama/run.md) | Run a model |
| [x ollama pull](/mod/ollama/pull.md) | Pull a model from a registry |
| [x ollama push](/mod/ollama/push.md) | Push a model to a registry |
| [x ollama help](/mod/ollama/help.md) | Help about any command |
| [x ollama ls](/mod/ollama/ls.md) | View locally downloaded models |
| [x ollama cp](/mod/ollama/cp.md) | Copy a model |
| [x ollama rm](/mod/ollama/rm.md) | Remove a model |
