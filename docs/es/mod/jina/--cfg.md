---
url: /es/mod/jina/--cfg.md
---
# x jina --cfg

Gestionar elementos de configuración como apikey, etc.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x jina --cfg cat](#x-jina-cfg-cat) | Mostrar el elemento de configuración |
| [x jina --cfg apikey=](#x-jina-cfg-apikey) | clave de API |
| [x jina --cfg embedModel=](#x-jina-cfg-embedmodel) | Elegir el modelo de embedding |
| [x jina --cfg rerankerModel=](#x-jina-cfg-rerankermodel) | Elegir el modelo de reranker |
| [x jina --cfg proxy=](#x-jina-cfg-proxy) | Establecer el proxy |
| [x jina --cfg set](#x-jina-cfg-set) | Establecer la configuración de jina |
| [x jina --cfg rm](#x-jina-cfg-rm) | Eliminar el elemento de configuración especificado |


### x jina --cfg cat

Mostrar el elemento de configuración


- **Uso**:

```sh
x jina --cfg|cfg cat
```

### x jina --cfg apikey=

clave de API


- **Uso**:

```sh
x jina --cfg|cfg apikey=
```

### x jina --cfg embedModel=

Elegir el modelo de embedding


- **Uso**:

```sh
x jina --cfg|cfg embedModel=
```

### x jina --cfg rerankerModel=

Elegir el modelo de reranker


- **Uso**:

```sh
x jina --cfg|cfg rerankerModel=
```

### x jina --cfg proxy=

Establecer el proxy


- **Uso**:

```sh
x jina --cfg|cfg proxy=
```

### x jina --cfg set

Establecer la configuración de jina


- **Uso**:

```sh
x jina --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `embedModel=` &#124; `rerankerModel=` &#124; `proxy` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x jina --cfg set apikey=](#x-jina-cfg-set-apikey) | token privado |
| [x jina --cfg set embedModel=](#x-jina-cfg-set-embedmodel) | Elegir el modelo de embedding |
| [x jina --cfg set rerankerModel=](#x-jina-cfg-set-rerankermodel) | Elegir el modelo de reranker |
| [x jina --cfg set proxy=](#x-jina-cfg-set-proxy) | Configuración del proxy |


### x jina --cfg set apikey=

token privado


- **Uso**:

```sh
x jina --cfg|cfg set apikey=
```

### x jina --cfg set embedModel=

Elegir el modelo de embedding


- **Uso**:

```sh
x jina --cfg|cfg set embedModel=
```

### x jina --cfg set rerankerModel=

Elegir el modelo de reranker


- **Uso**:

```sh
x jina --cfg|cfg set rerankerModel=
```

### x jina --cfg set proxy=

Configuración del proxy


- **Uso**:

```sh
x jina --cfg|cfg set proxy=
```

### x jina --cfg rm

Eliminar el elemento de configuración especificado


- **Uso**:

```sh
x jina --cfg|cfg rm
```