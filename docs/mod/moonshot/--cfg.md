---
url: /mod/moonshot/--cfg.md
---
# x moonshot --cfg

Manage config item like apikey, etc

## Examples

Set the default model to kimi-k2-0711-preview .

```sh
x moonshot --cfg model="kimi-k2-0711-preview "
```

Print the current configuration of the moonshot module.

```sh
x moonshot --cfg cat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x moonshot --cfg cat](#x-moonshot-cfg-cat) | Output config item |
| [x moonshot --cfg apikey=](#x-moonshot-cfg-apikey) | apikey |
| [x moonshot --cfg model=](#x-moonshot-cfg-model) | model choose（default kimi-latest） |
| [x moonshot --cfg maxtoken=](#x-moonshot-cfg-maxtoken) | Set max token, not necessary |
| [x moonshot --cfg set](#x-moonshot-cfg-set) | Setting moonshot config |
| [x moonshot --cfg rm](#x-moonshot-cfg-rm) | Remove specified config item |


### x moonshot --cfg cat

Output config item


- **Usage**:

```sh
x moonshot --cfg|cfg cat
```

### x moonshot --cfg apikey=

apikey


- **Usage**:

```sh
x moonshot --cfg|cfg apikey=
```

### x moonshot --cfg model=

model choose（default kimi-latest）


- **Usage**:

```sh
x moonshot --cfg|cfg model=
```

### x moonshot --cfg maxtoken=

Set max token, not necessary


- **Usage**:

```sh
x moonshot --cfg|cfg maxtoken=
```

### x moonshot --cfg set

Setting moonshot config


- **Usage**:

```sh
x moonshot --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x moonshot --cfg set apikey=](#x-moonshot-cfg-set-apikey) | 私人令牌 |
| [x moonshot --cfg set model=](#x-moonshot-cfg-set-model) | model choose（default kimi-latest） |
| [x moonshot --cfg set maxtoken=](#x-moonshot-cfg-set-maxtoken) | Set max token, not necessary |


### x moonshot --cfg set apikey=

私人令牌


- **Usage**:

```sh
x moonshot --cfg|cfg set apikey=
```

### x moonshot --cfg set model=

model choose（default kimi-latest）


- **Usage**:

```sh
x moonshot --cfg|cfg set model=
```

### x moonshot --cfg set maxtoken=

Set max token, not necessary


- **Usage**:

```sh
x moonshot --cfg|cfg set maxtoken=
```

### x moonshot --cfg rm

Remove specified config item


- **Usage**:

```sh
x moonshot --cfg|cfg rm
```