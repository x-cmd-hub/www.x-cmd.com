---
url: /mod/zhipu.md
---
# x zhipu

Use Zhipu AI Model


::: tip
- Zhipu official website: https://bigmodel.cn
- Get Zhipu API Key: https://bigmodel.cn/usercenter/proj-mgmt/apikeys
- Interactive env use `x zhipu init` to initialize configuration. The configure will be saved locally.
- Run command `x zhipu --cfg apikey=<apikey>` to add access apikey.
:::


## Examples

Test using Zhipu AI models

```sh
@glm "What is the history of the Great Wall?"
@glm --model glm-4.7 "How many Rs are there in the word strawberry?"'

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x zhipu init](/mod/zhipu/init.md) | Initialize the configuration using interactive mode |
| [x zhipu --cfg](/mod/zhipu/--cfg.md) | Manage config item like apikey and model |
| [x zhipu --cur](/mod/zhipu/--cur.md) | current session default value management |
