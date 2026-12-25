---
url: /pt-pt/mod/jina/--cfg.md
---
# x jina --cfg

Gerir itens de configuração como apikey, etc.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x jina --cfg cat](#x-jina-cfg-cat) | Mostrar o item de configuração |
| [x jina --cfg apikey=](#x-jina-cfg-apikey) | chave de API |
| [x jina --cfg embedModel=](#x-jina-cfg-embedmodel) | Escolher o modelo de embedding |
| [x jina --cfg rerankerModel=](#x-jina-cfg-rerankermodel) | Escolher o modelo de reranker |
| [x jina --cfg proxy=](#x-jina-cfg-proxy) | Definir o proxy |
| [x jina --cfg set](#x-jina-cfg-set) | Definir a configuração do jina |
| [x jina --cfg rm](#x-jina-cfg-rm) | Remover o item de configuração especificado |


### x jina --cfg cat

Mostrar o item de configuração


- **Utilização**:

```sh
x jina --cfg|cfg cat
```

### x jina --cfg apikey=

chave de API


- **Utilização**:

```sh
x jina --cfg|cfg apikey=
```

### x jina --cfg embedModel=

Escolher o modelo de embedding


- **Utilização**:

```sh
x jina --cfg|cfg embedModel=
```

### x jina --cfg rerankerModel=

Escolher o modelo de reranker


- **Utilização**:

```sh
x jina --cfg|cfg rerankerModel=
```

### x jina --cfg proxy=

Definir o proxy


- **Utilização**:

```sh
x jina --cfg|cfg proxy=
```

### x jina --cfg set

Definir a configuração do jina


- **Utilização**:

```sh
x jina --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `embedModel=` &#124; `rerankerModel=` &#124; `proxy` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x jina --cfg set apikey=](#x-jina-cfg-set-apikey) | token privado |
| [x jina --cfg set embedModel=](#x-jina-cfg-set-embedmodel) | Escolher o modelo de embedding |
| [x jina --cfg set rerankerModel=](#x-jina-cfg-set-rerankermodel) | Escolher o modelo de reranker |
| [x jina --cfg set proxy=](#x-jina-cfg-set-proxy) | Configuração do proxy |


### x jina --cfg set apikey=

token privado


- **Utilização**:

```sh
x jina --cfg|cfg set apikey=
```

### x jina --cfg set embedModel=

Escolher o modelo de embedding


- **Utilização**:

```sh
x jina --cfg|cfg set embedModel=
```

### x jina --cfg set rerankerModel=

Escolher o modelo de reranker


- **Utilização**:

```sh
x jina --cfg|cfg set rerankerModel=
```

### x jina --cfg set proxy=

Configuração do proxy


- **Utilização**:

```sh
x jina --cfg|cfg set proxy=
```

### x jina --cfg rm

Remover o item de configuração especificado


- **Utilização**:

```sh
x jina --cfg|cfg rm
```