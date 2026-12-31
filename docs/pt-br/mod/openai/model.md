---
url: /pt-br/mod/openai/model.md
---
# x openai model

Obter informações do modelo

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x openai model ls](#x-openai-model-ls) | Listar todos os modelos |
| [x openai model ll](#x-openai-model-ll) | Obter informações detalhadas do modelo |
| [x openai model set](#x-openai-model-set) | Definir o modelo padrão |
| [x openai model get](#x-openai-model-get) | Obter o modelo atualmente ativo |


### x openai model ls

Listar todos os modelos


- **Uso**:

```sh
x openai model ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Formato de saída<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x openai model ll

Obter informações detalhadas do modelo


- **Uso**:

```sh
x openai model ll
```

### x openai model set

Definir o modelo padrão


- **Uso**:

```sh
x openai model set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Modelo a definir |


### x openai model get

Obter o modelo atualmente ativo


- **Uso**:

```sh
x openai model get
```