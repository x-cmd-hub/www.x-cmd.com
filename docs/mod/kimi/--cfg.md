---
url: /mod/kimi/--cfg.md
---
# x kimi --cfg

Manage config item like apikey, etc

## Examples

Print the current configuration of the kimi module.

```sh
x kimi --cfg cat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x kimi --cfg cat](#x-kimi-cfg-cat) | Output config item |
| [x kimi --cfg apikey=](#x-kimi-cfg-apikey) | apikey |
| [x kimi --cfg model=](#x-kimi-cfg-model) | model choose（default kimi-for-code） |
| [x kimi --cfg maxtoken=](#x-kimi-cfg-maxtoken) | Set max token, not necessary |
| [x kimi --cfg set](#x-kimi-cfg-set) | Setting kimi code config |


### x kimi --cfg cat

Output config item


- **Usage**:

```sh
x kimi --cfg|cfg cat
```

### x kimi --cfg apikey=

apikey


- **Usage**:

```sh
x kimi --cfg|cfg apikey=
```

### x kimi --cfg model=

model choose（default kimi-for-code）


- **Usage**:

```sh
x kimi --cfg|cfg model=
```

### x kimi --cfg maxtoken=

Set max token, not necessary


- **Usage**:

```sh
x kimi --cfg|cfg maxtoken=
```

### x kimi --cfg set

Setting kimi code config


- **Usage**:

```sh
x kimi --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x kimi --cfg set apikey=](#x-kimi-cfg-set-apikey) | 私人令牌 |
| [x kimi --cfg set model=](#x-kimi-cfg-set-model) | model choose（default kimi-for-code） |
| [x kimi --cfg set maxtoken=](#x-kimi-cfg-set-maxtoken) | Set max token, not necessary |


### x kimi --cfg set apikey=

私人令牌


- **Usage**:

```sh
x kimi --cfg|cfg set apikey=
```

### x kimi --cfg set model=

model choose（default kimi-for-code）


- **Usage**:

```sh
x kimi --cfg|cfg set model=
```

### x kimi --cfg set maxtoken=

Set max token, not necessary


- **Usage**:

```sh
x kimi --cfg|cfg set maxtoken=
```