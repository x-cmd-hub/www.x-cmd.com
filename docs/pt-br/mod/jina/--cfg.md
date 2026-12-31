---
url: /pt-br/mod/jina/--cfg.md
---
# x jina --cfg

Gerenciar itens de configuração como apikey, etc.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x jina --cfg cat](#x-jina-cfg-cat) | Exibir o item de configuração |
| [x jina --cfg apikey=](#x-jina-cfg-apikey) | chave de API |
| [x jina --cfg embedModel=](#x-jina-cfg-embedmodel) | Escolher o modelo de embedding |
| [x jina --cfg rerankerModel=](#x-jina-cfg-rerankermodel) | Escolher o modelo de reranker |
| [x jina --cfg proxy=](#x-jina-cfg-proxy) | Definir o proxy |
| [x jina --cfg set](#x-jina-cfg-set) | Definir a configuração do jina |
| [x jina --cfg rm](#x-jina-cfg-rm) | Remover o item de configuração especificado |


### x jina --cfg cat

Exibir o item de configuração


- **Uso**:

```sh
x jina --cfg|cfg cat
```

### x jina --cfg apikey=

chave de API


- **Uso**:

```sh
x jina --cfg|cfg apikey=
```

### x jina --cfg embedModel=

Escolher o modelo de embedding


- **Uso**:

```sh
x jina --cfg|cfg embedModel=
```

### x jina --cfg rerankerModel=

Escolher o modelo de reranker


- **Uso**:

```sh
x jina --cfg|cfg rerankerModel=
```

### x jina --cfg proxy=

Definir o proxy


- **Uso**:

```sh
x jina --cfg|cfg proxy=
```

### x jina --cfg set

Definir a configuração do jina


- **Uso**:

```sh
x jina --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `embedModel=` &#124; `rerankerModel=` &#124; `proxy` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x jina --cfg set apikey=](#x-jina-cfg-set-apikey) | token privado |
| [x jina --cfg set embedModel=](#x-jina-cfg-set-embedmodel) | Escolher o modelo de embedding |
| [x jina --cfg set rerankerModel=](#x-jina-cfg-set-rerankermodel) | Escolher o modelo de reranker |
| [x jina --cfg set proxy=](#x-jina-cfg-set-proxy) | Configuração do proxy |


### x jina --cfg set apikey=

token privado


- **Uso**:

```sh
x jina --cfg|cfg set apikey=
```

### x jina --cfg set embedModel=

Escolher o modelo de embedding


- **Uso**:

```sh
x jina --cfg|cfg set embedModel=
```

### x jina --cfg set rerankerModel=

Escolher o modelo de reranker


- **Uso**:

```sh
x jina --cfg|cfg set rerankerModel=
```

### x jina --cfg set proxy=

Configuração do proxy


- **Uso**:

```sh
x jina --cfg|cfg set proxy=
```

### x jina --cfg rm

Remover o item de configuração especificado


- **Uso**:

```sh
x jina --cfg|cfg rm
```