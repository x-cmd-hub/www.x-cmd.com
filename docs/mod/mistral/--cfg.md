---
url: /mod/mistral/--cfg.md
---
# x mistral --cfg

Manage config item like apikey, etc

## Examples

Set the default model to mistral-small.

```sh
x mistral --cfg model="mistral-small"
```

Print the current configuration of the mistral module.

```sh
x mistral --cfg cat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mistral --cfg cat](#x-mistral-cfg-cat) | Output config item |
| [x mistral --cfg apikey=](#x-mistral-cfg-apikey) | apikey |
| [x mistral --cfg model=](#x-mistral-cfg-model) | model choose（default mistral-pro） |
| [x mistral --cfg maxtoken=](#x-mistral-cfg-maxtoken) | Set max token, not necessary |
| [x mistral --cfg set](#x-mistral-cfg-set) | Setting mistral config |
| [x mistral --cfg rm](#x-mistral-cfg-rm) | Remove specified config item |


### x mistral --cfg cat

Output config item


- **Usage**:

```sh
x mistral --cfg cat
```

### x mistral --cfg apikey=

apikey


- **Usage**:

```sh
x mistral --cfg apikey=
```

### x mistral --cfg model=

model choose（default mistral-pro）


- **Usage**:

```sh
x mistral --cfg model=
```

### x mistral --cfg maxtoken=

Set max token, not necessary


- **Usage**:

```sh
x mistral --cfg maxtoken=
```

### x mistral --cfg set

Setting mistral config


- **Usage**:

```sh
x mistral --cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mistral --cfg set apikey=](#x-mistral-cfg-set-apikey) | 私人令牌 |
| [x mistral --cfg set model=](#x-mistral-cfg-set-model) | model choose（default mistral-pro） |
| [x mistral --cfg set maxtoken=](#x-mistral-cfg-set-maxtoken) | Set max token, not necessary |


### x mistral --cfg set apikey=

私人令牌


- **Usage**:

```sh
x mistral --cfg set apikey=
```

### x mistral --cfg set model=

model choose（default mistral-pro）


- **Usage**:

```sh
x mistral --cfg set model=
```

### x mistral --cfg set maxtoken=

Set max token, not necessary


- **Usage**:

```sh
x mistral --cfg set maxtoken=
```

### x mistral --cfg rm

Remove specified config item


- **Usage**:

```sh
x mistral --cfg rm
```