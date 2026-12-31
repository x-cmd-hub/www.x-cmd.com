---
url: /pt-br/mod/whisper/model.md
---
# x whisper model

Gerenciar os modelos locais

## Exemplo

Consultar o local de armazenamento do modelo

```sh
x whisper model which <model name>
```

Exportar o modelo base para o diretório model/test

```sh
x whisper model export base model/test
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x whisper model ls](#x-whisper-model-ls) | Listar todos os modelos baixáveis |
| [x whisper model which](#x-whisper-model-which) | Consultar o local de armazenamento do modelo |
| [x whisper model download](#x-whisper-model-download) | Baixar o modelo especificado |
| [x whisper model export](#x-whisper-model-export) | Exportar o modelo especificado |
| [x whisper model import](#x-whisper-model-import) | Importar o modelo especificado |
| [x whisper model rm](#x-whisper-model-rm) | Remover o modelo especificado |


### x whisper model ls

Listar todos os modelos baixáveis


- **Uso**:

```sh
x whisper model ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json` | Saída em formato JSON |
| `--csv` | Saída em formato CSV |


### x whisper model which

Consultar o local de armazenamento do modelo


- **Uso**:

```sh
x whisper model which <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x whisper model download

Baixar o modelo especificado


- **Uso**:

```sh
x whisper model download <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x whisper model export

Exportar o modelo especificado


- **Uso**:

```sh
x whisper model export <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |
| `#2` | Caminho do arquivo |


### x whisper model import

Importar o modelo especificado


- **Uso**:

```sh
x whisper model import <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo |
| `#2` | Nome do modelo |


### x whisper model rm

Remover o modelo especificado


- **Uso**:

```sh
x whisper model rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |
