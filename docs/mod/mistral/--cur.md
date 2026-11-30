---
url: /mod/mistral/--cur.md
---
# x mistral --cur

current session default value management


::: info
- apikey: Set up the API key of mistral key
- model: Set the model of mistral ai
- endpoint: Set endpoint, not necessary
- proxy: Set up the network proxy for API requests
:::


## Usage

```sh
x mistral --cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mistral --cur clear](#x-mistral-cur-clear) | Clear all setting default in the current session and reback the default value of the config record |
| [x mistral --cur ls](#x-mistral-cur-ls) | List all current value in the session |


### x mistral --cur clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x mistral --cur clear
```

### x mistral --cur ls

List all current value in the session


- **Usage**:

```sh
x mistral --cur ls
```