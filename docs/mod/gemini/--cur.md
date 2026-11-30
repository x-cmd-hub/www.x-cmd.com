---
url: /mod/gemini/--cur.md
---
# x gemini --cur

current session default value management


::: info
- apikey: Set up the API key of gemini key
- model: Set the model of gemini ai
- endpoint: Set endpoint, not necessary
- proxy: Set up the network proxy for API requests
:::


## Usage

```sh
x gemini --cur [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `endpoint=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gemini --cur clear](#x-gemini-cur-clear) | Clear all setting default in the current session and reback the default value of the config record |


### x gemini --cur clear

Clear all setting default in the current session and reback the default value of the config record


- **Usage**:

```sh
x gemini --cur clear
```