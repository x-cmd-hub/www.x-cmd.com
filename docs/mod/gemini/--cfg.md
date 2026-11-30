---
url: /mod/gemini/--cfg.md
---
# x gemini --cfg

Manage config item like apikey, etc


::: info
- apikey: Set up the API key of gemini key
- model: Set the model of gemini ai
- temperature: Setting the Randomness of Gemini AI Text Generation
- proxy: Set up the network proxy for API requests
:::


## Examples

Set the default model to gemini-3-pro-preview.

```sh
x gemini --cfg model="gemini-3-pro-preview"
```

Print the current configuration of the gemini module.

```sh
x gemini --cfg cat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gemini --cfg cat](#x-gemini-cfg-cat) | Output config item |
| [x gemini --cfg apikey=](#x-gemini-cfg-apikey) | apikey |
| [x gemini --cfg model=](#x-gemini-cfg-model) | model choose |
| [x gemini --cfg proxy=](#x-gemini-cfg-proxy) | set proxy |
| [x gemini --cfg endpoint=](#x-gemini-cfg-endpoint) | API endpoint. [default: https://generativelanguage.googleapis.com] |
| [x gemini --cfg set](#x-gemini-cfg-set) | Setting gemini config |
| [x gemini --cfg rm](#x-gemini-cfg-rm) | Remove specified config item |


### x gemini --cfg cat

Output config item


- **Usage**:

```sh
x gemini --cfg cat
```

### x gemini --cfg apikey=

apikey


- **Usage**:

```sh
x gemini --cfg apikey=
```

### x gemini --cfg model=

model choose


- **Usage**:

```sh
x gemini --cfg model=
```

### x gemini --cfg proxy=

set proxy


- **Usage**:

```sh
x gemini --cfg proxy=
```

### x gemini --cfg endpoint=

API endpoint. [default: https://generativelanguage.googleapis.com]


- **Usage**:

```sh
x gemini --cfg endpoint=
```

### x gemini --cfg set

Setting gemini config


- **Usage**:

```sh
x gemini --cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy` &#124; `endpoint=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gemini --cfg set apikey=](#x-gemini-cfg-set-apikey) | 私人令牌 |
| [x gemini --cfg set model=](#x-gemini-cfg-set-model) | model choose |
| [x gemini --cfg set proxy=](#x-gemini-cfg-set-proxy) | 代理配置 |
| [x gemini --cfg set endpoint=](#x-gemini-cfg-set-endpoint) | API endpoint. [default: https://generativelanguage.googleapis.com] |


### x gemini --cfg set apikey=

私人令牌


- **Usage**:

```sh
x gemini --cfg set apikey=
```

### x gemini --cfg set model=

model choose


- **Usage**:

```sh
x gemini --cfg set model=
```

### x gemini --cfg set proxy=

代理配置


- **Usage**:

```sh
x gemini --cfg set proxy=
```

### x gemini --cfg set endpoint=

API endpoint. [default: https://generativelanguage.googleapis.com]


- **Usage**:

```sh
x gemini --cfg set endpoint=
```

### x gemini --cfg rm

Remove specified config item


- **Usage**:

```sh
x gemini --cfg rm
```