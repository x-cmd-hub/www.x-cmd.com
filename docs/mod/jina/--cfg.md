---
url: /mod/jina/--cfg.md
---
# x jina --cfg

Manage config item like apikey, etc

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x jina --cfg cat](#x-jina-cfg-cat) | Output config item |
| [x jina --cfg apikey=](#x-jina-cfg-apikey) | apikey |
| [x jina --cfg embedModel=](#x-jina-cfg-embedmodel) | Embedding model choose |
| [x jina --cfg rerankerModel=](#x-jina-cfg-rerankermodel) | Reranker Model model choose |
| [x jina --cfg proxy=](#x-jina-cfg-proxy) | set proxy |
| [x jina --cfg set](#x-jina-cfg-set) | Setting jina config |
| [x jina --cfg rm](#x-jina-cfg-rm) | Remove specified config item |


### x jina --cfg cat

Output config item


- **Usage**:

```sh
x jina --cfg|cfg cat
```

### x jina --cfg apikey=

apikey


- **Usage**:

```sh
x jina --cfg|cfg apikey=
```

### x jina --cfg embedModel=

Embedding model choose


- **Usage**:

```sh
x jina --cfg|cfg embedModel=
```

### x jina --cfg rerankerModel=

Reranker Model model choose


- **Usage**:

```sh
x jina --cfg|cfg rerankerModel=
```

### x jina --cfg proxy=

set proxy


- **Usage**:

```sh
x jina --cfg|cfg proxy=
```

### x jina --cfg set

Setting jina config


- **Usage**:

```sh
x jina --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `apikey=` &#124; `embedModel=` &#124; `rerankerModel=` &#124; `proxy` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x jina --cfg set apikey=](#x-jina-cfg-set-apikey) | 私人令牌 |
| [x jina --cfg set embedModel=](#x-jina-cfg-set-embedmodel) | Embedding model choose |
| [x jina --cfg set rerankerModel=](#x-jina-cfg-set-rerankermodel) | Reranker Model model choose |
| [x jina --cfg set proxy=](#x-jina-cfg-set-proxy) | 代理配置 |


### x jina --cfg set apikey=

私人令牌


- **Usage**:

```sh
x jina --cfg|cfg set apikey=
```

### x jina --cfg set embedModel=

Embedding model choose


- **Usage**:

```sh
x jina --cfg|cfg set embedModel=
```

### x jina --cfg set rerankerModel=

Reranker Model model choose


- **Usage**:

```sh
x jina --cfg|cfg set rerankerModel=
```

### x jina --cfg set proxy=

代理配置


- **Usage**:

```sh
x jina --cfg|cfg set proxy=
```

### x jina --cfg rm

Remove specified config item


- **Usage**:

```sh
x jina --cfg|cfg rm
```