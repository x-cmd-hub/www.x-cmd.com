---
url: /mod/moonshot.md
---
# x moonshot

Use the AI services provided by Moonshot, the large model from Moonshot is called Kimi


::: tip
- Get moonshot api key: https://platform.moonshot.cn/console/api-keys
- Interactive env use `x moonshot init` to initialize configuration. The configure will be saved locally.
- Run command `x moonshot --cfg apikey=<apikey>` to add access apikey.
:::


## Examples

Translate the content of the file into Chinese

```sh
x moonshot chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Translate the file content into Chinese (using alias)

```sh
@kimi --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Calculate the number of tokens consumed

```sh
x moonshot chat request --count --file ./abstract.cn.md "Translate to chinese"
```

List all models

```sh
x moonshot model ls
```
## Introduction



The Moonshot module is the command-line tool for the Moonshot model Kimi, driven by x-cmd, primarily utilizing posix shell, awk, and curl to function.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x moonshot init](/mod/moonshot/init.md) | Initialize the configuration using interactive mode |
| [x moonshot --cur](/mod/moonshot/--cur.md) | current session default value management |
| [x moonshot --cfg](/mod/moonshot/--cfg.md) | Manage config item like apikey, etc |
| [x moonshot chat](/mod/moonshot/chat.md) | chat with moonshot |
| [x moonshot file](/mod/moonshot/file.md) | File management |
| [x moonshot balance](/mod/moonshot/balance.md) | Account balance inquiry |
| [x moonshot model](/mod/moonshot/model.md) | Model viewing and management |
