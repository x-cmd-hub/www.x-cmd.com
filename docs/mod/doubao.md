---
url: /mod/doubao.md
---
# x doubao

Access Doubao Large Model via Volcano Ark Platform


::: tip
- Official website: https://www.volcengine.com/product/doubao
- Get Doubao API Key: https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
- Interactive env use `x doubao init` to initialize configuration. The configure will be saved locally.
- Run command `x doubao --cfg apikey=<apikey>` to add access apikey.
:::


## Examples

Test using Doubao LLM

```sh
@doubao "What is the history of the Great Wall?"
```

Test using Doubao doubao-seed-1-8-251228 model

```sh
@doubao --model doubao-seed-1-8-251228 "How many Rs are there in the word strawberry?"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x doubao init](/mod/doubao/init.md) | Initialize the configuration using interactive mode |
| [x doubao --cfg](/mod/doubao/--cfg.md) | Manage config item like apikey and model |
| [x doubao --cur](/mod/doubao/--cur.md) | current session default value management |
