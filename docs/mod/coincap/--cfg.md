---
url: /mod/coincap/--cfg.md
---
# x coincap --cfg

Manage config item like apikey, etc


::: info
- apikey: Set up the API key of CoinCap key
- proxy: Set up the network proxy for API requests
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x coincap --cfg cat](#x-coincap-cfg-cat) | Output config item |
| [x coincap --cfg apikey=](#x-coincap-cfg-apikey) | apikey |
| [x coincap --cfg proxy=](#x-coincap-cfg-proxy) | set proxy |
| [x coincap --cfg set](#x-coincap-cfg-set) | Setting CoinCap config |


### x coincap --cfg cat

Output config item


- **Usage**:

```sh
x coincap --cfg cat
```

### x coincap --cfg apikey=

apikey


- **Usage**:

```sh
x coincap --cfg apikey=
```

### x coincap --cfg proxy=

set proxy


- **Usage**:

```sh
x coincap --cfg proxy=
```

### x coincap --cfg set

Setting CoinCap config


- **Usage**:

```sh
x coincap --cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x coincap --cfg set apikey=](#x-coincap-cfg-set-apikey) | 私人令牌 |
| [x coincap --cfg set proxy=](#x-coincap-cfg-set-proxy) | 代理配置 |


### x coincap --cfg set apikey=

私人令牌


- **Usage**:

```sh
x coincap --cfg set apikey=
```

### x coincap --cfg set proxy=

代理配置


- **Usage**:

```sh
x coincap --cfg set proxy=
```