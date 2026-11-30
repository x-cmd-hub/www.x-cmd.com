---
url: /mod/moonshot/--cur.md
---
# x moonshot --cur

current session default value management


::: info
- apikey: Set up the API key of moonshot key
- model: Set the model of moonshot ai
- endpoint: Set endpoint, not necessary
- proxy: Set up the network proxy for API requests
:::


## Usage

```sh
x moonshot --cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x moonshot --cur clear](#x-moonshot-cur-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x moonshot --cur ls](#x-moonshot-cur-ls) | List all current value in the session |


### x moonshot --cur clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x moonshot --cur clear
```

### x moonshot --cur ls

List all current value in the session


- **Usage**:

```sh
x moonshot --cur ls
```