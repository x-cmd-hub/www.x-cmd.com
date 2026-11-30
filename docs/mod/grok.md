---
url: /mod/grok.md
---
# x grok

Use xAI grok Model


::: tip
- Get xAI API Key: https://console.x.ai/team/default/api-keys
- Interactive env use `x grok init` to initialize configuration. The configure will be saved locally.
- Run command `x grok --cfg apikey=<apikey>` to add access apikey.
- This module is still in the public experimental stage. If you encounter any issues, please feel free to submit an issue for feedback.
:::


## Examples

Test using xAI grok model

```sh
@grok "What is the history of the Great Wall?"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x grok init](/mod/grok/init.md) | Initialize the configuration using interactive mode |
| [x grok --cfg](/mod/grok/--cfg.md) | Manage config item like apikey and model |
| [x grok --cur](/mod/grok/--cur.md) | current session default value management |
| [x grok model](/mod/grok/model.md) | Model viewing and management |
