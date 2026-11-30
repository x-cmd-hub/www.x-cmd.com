---
url: /mod/deepseek.md
---
# x deepseek

Use DeepSeek AI Model


::: tip
- Get DeepSeek API Key: https://platform.deepseek.com/api-keys
- Interactive env use `x deepseek init` to initialize configuration. The configure will be saved locally.
- Run command `x deepseek --cfg apikey=<apikey>` to add access apikey.
:::


## Examples

Test using DeepSeek V3 model

```sh
@ds "What is the history of the Great Wall?"
```

Test using DeepSeek reasoning model

```sh
@ds --model deepseek-reasoner "How many Rs are there in the word strawberry?"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x deepseek init](/mod/deepseek/init.md) | Initialize the configuration using interactive mode |
| [x deepseek --cfg](/mod/deepseek/--cfg.md) | Manage config item like apikey and model |
| [x deepseek --cur](/mod/deepseek/--cur.md) | current session default value management |
| [x deepseek b](/mod/deepseek/b.md) | Get user current balance |
