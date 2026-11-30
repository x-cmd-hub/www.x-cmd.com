---
url: /mod/deepseek/--cfg.md
---
# x deepseek --cfg

Manage config item like apikey and model

## Examples

Set the default model to deepseek-reasoner.

```sh
x deepseek --cfg model="deepseek-reasoner"
```

Print the current configuration of the deepseek module.

```sh
x deepseek --cfg cat
```

## Usage

```sh
x deepseek --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x deepseek --cfg clear](#x-deepseek-cfg-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x deepseek --cfg cat](#x-deepseek-cfg-cat) | List all current value in the session |


### x deepseek --cfg clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x deepseek --cfg clear
```

### x deepseek --cfg cat

List all current value in the session


- **Usage**:

```sh
x deepseek --cfg cat
```