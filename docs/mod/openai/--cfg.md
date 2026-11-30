---
url: /mod/openai/--cfg.md
---
# x openai --cfg

Manage configuration items such as API key, default proxy, and more


::: info
- apikey: Set the OpenAI API key
- model: Set the OpenAI model
- maxtoken: Set the maximum tokens for GPT (optional)
- proxy: Set the network proxy for API requests
:::


## Examples

Set the default model to gpt-5.1.

```sh
x openai --cfg model="gpt-5.1"
```

Print the current configuration of the openai module.

```sh
x openai --cfg cat
```

## Usage

```sh
x openai --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openai --cfg clear](#x-openai-cfg-clear) | Clear all default settings in the current session and revert to the default values from the config record |
| [x openai --cfg cat](#x-openai-cfg-cat) | List all current values in the session |


### x openai --cfg clear

Clear all default settings in the current session and revert to the default values from the config record


- **Usage**:

```sh
x openai --cfg clear
```

### x openai --cfg cat

List all current values in the session


- **Usage**:

```sh
x openai --cfg cat
```