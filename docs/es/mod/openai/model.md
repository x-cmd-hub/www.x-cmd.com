---
url: /es/mod/openai/model.md
---
# x openai model

Obtener información del modelo

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x openai model ls](#x-openai-model-ls) | Listar todos los modelos |
| [x openai model ll](#x-openai-model-ll) | Obtener información detallada del modelo |
| [x openai model set](#x-openai-model-set) | Establecer el modelo predeterminado |
| [x openai model get](#x-openai-model-get) | Obtener el modelo activo actualmente |


### x openai model ls

Listar todos los modelos


- **Uso**:

```sh
x openai model ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Formato de salida<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x openai model ll

Obtener información detallada del modelo


- **Uso**:

```sh
x openai model ll
```

### x openai model set

Establecer el modelo predeterminado


- **Uso**:

```sh
x openai model set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Modelo que se establecerá |


### x openai model get

Obtener el modelo activo actualmente


- **Uso**:

```sh
x openai model get
```