---
url: /pt-pt/mod/llmf/model.md
---
# x llmf model

Gestão de modelos locais com transferência, importação, exportação e consulta

## Exemplos

Exemplo: listar os modelos locais já transferidos

```sh
x llmf model ls
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x llmf model default](#x-llmf-model-default) | Gerir as definições do modelo predefinido |
| [x llmf model ls](#x-llmf-model-ls) | Listar os modelos transferidos localmente |
| [x llmf model la](#x-llmf-model-la) | Explorar interativamente todos os modelos transferíveis (interface TUI) |
| [x llmf model info](#x-llmf-model-info) | Ver informação detalhada do modelo |
| [x llmf model which](#x-llmf-model-which) | Consultar o caminho de armazenamento local do modelo |
| [x llmf model download](#x-llmf-model-download) | Transferir o modelo especificado a partir do repositório |
| [x llmf model export](#x-llmf-model-export) | Exportar o modelo local para um diretório especificado |
| [x llmf model import](#x-llmf-model-import) | Importar um ficheiro GGUF externo como modelo local |
| [x llmf model remove](#x-llmf-model-remove) | Remover o modelo transferido localmente |


### x llmf model default

Gerir as definições do modelo predefinido


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x llmf model default get](#x-llmf-model-default-get) | Ver o modelo predefinido atual |
| [x llmf model default set](#x-llmf-model-default-set) | Definir o modelo predefinido |


### x llmf model default get

Ver o modelo predefinido atual


- **Utilização**:

```sh
x llmf model default get
```

### x llmf model default set

Definir o modelo predefinido


- **Utilização**:

```sh
x llmf model default set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x llmf model ls

Listar os modelos transferidos localmente


- **Utilização**:

```sh
x llmf model ls
```

### x llmf model la

Explorar interativamente todos os modelos transferíveis (interface TUI)


- **Utilização**:

```sh
x llmf model la
```

### x llmf model info

Ver informação detalhada do modelo


- **Utilização**:

```sh
x llmf model info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x llmf model which

Consultar o caminho de armazenamento local do modelo


- **Utilização**:

```sh
x llmf model which <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x llmf model download

Transferir o modelo especificado a partir do repositório


- **Utilização**:

```sh
x llmf model download <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x llmf model export

Exportar o modelo local para um diretório especificado


- **Exemplos**:

Exportar o modelo local llava/llama-3-8b-v1_1/int4.gguf para o diretório de destino

```sh
x llmf model export llava/llama-3-8b-v1_1/int4.gguf path/to/target_directory
```

- **Utilização**:

```sh
x llmf model export <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |
| `#2` | Caminho do diretório de destino |


### x llmf model import

Importar um ficheiro GGUF externo como modelo local


- **Exemplos**:

Importar o ficheiro de origem como o modelo local llava/llama-3-8b-v1_1/int4.gguf

```sh
x llmf model import path/to/source_file llava/llama-3-8b-v1_1/int4.gguf
```

- **Utilização**:

```sh
x llmf model import <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro de origem |
| `#2` | Nome do modelo de destino |


### x llmf model remove

Remover o modelo transferido localmente


- **Utilização**:

```sh
x llmf model remove <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |
