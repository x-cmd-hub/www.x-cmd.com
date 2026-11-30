---
url: /mod/openai/model.md
---
# x openai model

Retrieve model information

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openai model ls](#x-openai-model-ls) | List all models |
| [x openai model ll](#x-openai-model-ll) | Get detailed model information |
| [x openai model set](#x-openai-model-set) | Set the default model |
| [x openai model get](#x-openai-model-get) | Get the currently active model |


### x openai model ls

List all models


- **Usage**:

```sh
x openai model ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Output format<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x openai model ll

Get detailed model information


- **Usage**:

```sh
x openai model ll
```

### x openai model set

Set the default model


- **Usage**:

```sh
x openai model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Model to set |


### x openai model get

Get the currently active model


- **Usage**:

```sh
x openai model get
```