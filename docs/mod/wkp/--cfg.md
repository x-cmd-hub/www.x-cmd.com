---
url: /mod/wkp/--cfg.md
---
# x wkp --cfg

Manage config item like proxy, API endpoint


::: info
- proxy: Set up the network proxy for API requests
- endpoint: Set up the API endpoint for API requests, not necessary
:::


## Usage

```sh
x wkp --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x wkp --cfg clear](#x-wkp-cfg-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x wkp --cfg cat](#x-wkp-cfg-cat) | Get all current value in the session |


### x wkp --cfg clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x wkp --cfg clear
```

### x wkp --cfg cat

Get all current value in the session


- **Usage**:

```sh
x wkp --cfg cat
```