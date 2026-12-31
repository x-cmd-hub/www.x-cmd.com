---
url: /pt-br/mod/llmf/model.md
---
# x llmf model

Gestão de modelos locais com download, importação, exportação e consulta

## Exemplo

Exemplo: listar os modelos locais já transferidos

```sh
x llmf model ls
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x llmf model default](#x-llmf-model-default) | Gerenciar as configurações do modelo padrão |
| [x llmf model ls](#x-llmf-model-ls) | Listar os modelos transferidos localmente |
| [x llmf model la](#x-llmf-model-la) | Explorar interativamente todos os modelos transferíveis (interface TUI) |
| [x llmf model info](#x-llmf-model-info) | Ver informação detalhada do modelo |
| [x llmf model which](#x-llmf-model-which) | Consultar o caminho de armazenamento local do modelo |
| [x llmf model download](#x-llmf-model-download) | Transferir o modelo especificado a partir do repositório |
| [x llmf model export](#x-llmf-model-export) | Exportar o modelo local para um diretório especificado |
| [x llmf model import](#x-llmf-model-import) | Importar um arquivo GGUF externo como modelo local |
| [x llmf model remove](#x-llmf-model-remove) | Remover o modelo transferido localmente |


### x llmf model default

Gerenciar as configurações do modelo padrão


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x llmf model default get](#x-llmf-model-default-get) | Ver o modelo padrão atual |
| [x llmf model default set](#x-llmf-model-default-set) | Definir o modelo padrão |


### x llmf model default get

Ver o modelo padrão atual


- **Uso**:

```sh
x llmf model default get
```

### x llmf model default set

Definir o modelo padrão


- **Uso**:

```sh
x llmf model default set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x llmf model ls

Listar os modelos transferidos localmente


- **Uso**:

```sh
x llmf model ls
```

### x llmf model la

Explorar interativamente todos os modelos transferíveis (interface TUI)


- **Uso**:

```sh
x llmf model la
```

### x llmf model info

Ver informação detalhada do modelo


- **Uso**:

```sh
x llmf model info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x llmf model which

Consultar o caminho de armazenamento local do modelo


- **Uso**:

```sh
x llmf model which <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x llmf model download

Transferir o modelo especificado a partir do repositório


- **Uso**:

```sh
x llmf model download <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x llmf model export

Exportar o modelo local para um diretório especificado


- **Exemplo**:

Exportar o modelo local llava/llama-3-8b-v1_1/int4.gguf para o diretório de destino

```sh
x llmf model export llava/llama-3-8b-v1_1/int4.gguf path/to/target_directory
```

- **Uso**:

```sh
x llmf model export <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |
| `#2` | Caminho do diretório de destino |


### x llmf model import

Importar um arquivo GGUF externo como modelo local


- **Exemplo**:

Importar o arquivo de origem como o modelo local llava/llama-3-8b-v1_1/int4.gguf

```sh
x llmf model import path/to/source_file llava/llama-3-8b-v1_1/int4.gguf
```

- **Uso**:

```sh
x llmf model import <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo de origem |
| `#2` | Nome do modelo de destino |


### x llmf model remove

Remover o modelo transferido localmente


- **Uso**:

```sh
x llmf model remove <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |
