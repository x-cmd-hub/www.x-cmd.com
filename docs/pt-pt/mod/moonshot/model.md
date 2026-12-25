---
url: /pt-pt/mod/moonshot/model.md
---
# x moonshot model

Visualização e gestão de modelos

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x moonshot model ls](#x-moonshot-model-ls) | Listar todos os modelos |
| [x moonshot model set](#x-moonshot-model-set) | Definir o modelo |
| [x moonshot model get](#x-moonshot-model-get) | Obter o modelo atual |


### x moonshot model ls

Listar todos os modelos


- **Utilização**:

```sh
x moonshot model ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Formato de saída<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x moonshot model set

Definir o modelo


- **Utilização**:

```sh
x moonshot model set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | modelo<br>`kimi-latest` &#124; `moonshot-v1-8k` &#124; `moonshot-v1-32k` &#124; `moonshot-v1-128k` |


### x moonshot model get

Obter o modelo atual


- **Utilização**:

```sh
x moonshot model get
```