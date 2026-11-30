---
url: /mod/clawhub/--cfg.md
---
# x clawhub --cfg

Manage config items (view/set/delete)

## Examples

Print the current configuration of the clawhub module.

```sh
x clawhub --cfg cat
```

Switch back to the main site (useful when mirror sync lags)

```sh
x clawhub --cfg endpoint="https://clawhub.ai"
```

## Usage

```sh
x clawhub --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x clawhub --cfg clear](#x-clawhub-cfg-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x clawhub --cfg cat](#x-clawhub-cfg-cat) | List all current value in the session |


### x clawhub --cfg clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x clawhub --cfg clear
```

### x clawhub --cfg cat

List all current value in the session


- **Usage**:

```sh
x clawhub --cfg cat
```