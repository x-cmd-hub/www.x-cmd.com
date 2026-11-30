---
url: /mod/mistral.md
---
# x mistral

Use the AI services provided by Mistral


::: tip
- Get mistral api key: mistral: https://console.mistral.ai/api-keys/
- Interactive env use `x mistral init` to initialize configuration. The configure will be saved locally.
- Run command `x mistral --cfg apikey=<apikey>` to add access apikey.
:::


## Examples

Translate the content of the file into Chinese

```sh
x mistral chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Translate the file content into Chinese (using alias)

```sh
@mistral --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

List all models

```sh
x mistral model ls
```
## Introduction

The Mistral module is the command-line client for Mistral's large models, driven by x-cmd, primarily utilizing posix shell, awk, and curl to function.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mistral init](/mod/mistral/init.md) | Initialize the configuration using interactive mode |
| [x mistral --cur](/mod/mistral/--cur.md) | current session default value management |
| [x mistral --cfg](/mod/mistral/--cfg.md) | Manage config item like apikey, etc |
| [x mistral chat](/mod/mistral/chat.md) | chat with mistral |
| [x mistral model](/mod/mistral/model.md) | Model viewing and management |
