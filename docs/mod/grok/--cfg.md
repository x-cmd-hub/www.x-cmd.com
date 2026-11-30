---
url: /mod/grok/--cfg.md
---
# x grok --cfg

Manage config item like apikey and model

## Usage

```sh
x grok --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x grok --cfg clear](#x-grok-cfg-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x grok --cfg cat](#x-grok-cfg-cat) | List all current value in the session |


### x grok --cfg clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x grok --cfg clear
```

### x grok --cfg cat

List all current value in the session


- **Usage**:

```sh
x grok --cfg cat
```