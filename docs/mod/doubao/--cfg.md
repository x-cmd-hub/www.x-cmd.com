---
url: /mod/doubao/--cfg.md
---
# x doubao --cfg

Manage config item like apikey and model

## Examples

Set the default model to doubao-seed-evolving.

```sh
x doubao --cfg model="doubao-seed-evolving"
```

Print the current configuration of the doubao module.

```sh
x doubao --cfg cat
```

## Usage

```sh
x doubao --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x doubao --cfg clear](#x-doubao-cfg-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x doubao --cfg cat](#x-doubao-cfg-cat) | List all current value in the session |


### x doubao --cfg clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x doubao --cfg clear
```

### x doubao --cfg cat

List all current value in the session


- **Usage**:

```sh
x doubao --cfg cat
```