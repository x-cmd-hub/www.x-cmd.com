---
url: /es/mod/moonshot/model.md
---
# x moonshot model

Visualización y gestión de modelos

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x moonshot model ls](#x-moonshot-model-ls) | Listar todos los modelos |
| [x moonshot model set](#x-moonshot-model-set) | Establecer el modelo |
| [x moonshot model get](#x-moonshot-model-get) | Obtener el modelo actual |


### x moonshot model ls

Listar todos los modelos


- **Uso**:

```sh
x moonshot model ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Formato de salida<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x moonshot model set

Establecer el modelo


- **Uso**:

```sh
x moonshot model set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | modelo<br>`kimi-latest` &#124; `moonshot-v1-8k` &#124; `moonshot-v1-32k` &#124; `moonshot-v1-128k` |


### x moonshot model get

Obtener el modelo actual


- **Uso**:

```sh
x moonshot model get
```