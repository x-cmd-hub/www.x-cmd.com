---
url: /mod/moonshot/model.md
---
# x moonshot model

Model viewing and management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x moonshot model ls](#x-moonshot-model-ls) | List all Model |
| [x moonshot model set](#x-moonshot-model-set) | Set model |
| [x moonshot model get](#x-moonshot-model-get) | Get current model |


### x moonshot model ls

List all Model


- **Usage**:

```sh
x moonshot model ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Output format<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x moonshot model set

Set model


- **Usage**:

```sh
x moonshot model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | model<br>`kimi-latest` &#124; `moonshot-v1-8k` &#124; `moonshot-v1-32k` &#124; `moonshot-v1-128k` |


### x moonshot model get

Get current model


- **Usage**:

```sh
x moonshot model get
```