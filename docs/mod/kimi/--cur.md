---
url: /mod/kimi/--cur.md
---
# x kimi --cur

current session default value management


::: info
- apikey: Set up the API key of kimi code key
- model: Set the model of kimi code ai
- endpoint: Set endpoint, not necessary
- proxy: Set up the network proxy for API requests
:::


## Usage

```sh
x kimi --cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x kimi --cur clear](#x-kimi-cur-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x kimi --cur ls](#x-kimi-cur-ls) | List all current value in the session |


### x kimi --cur clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x kimi --cur clear
```

### x kimi --cur ls

List all current value in the session


- **Usage**:

```sh
x kimi --cur ls
```