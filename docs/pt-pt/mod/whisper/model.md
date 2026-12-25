---
url: /pt-pt/mod/whisper/model.md
---
# x whisper model

Gerir os modelos locais

## Exemplos

Consultar o local de armazenamento do modelo

```sh
x whisper model which <model name>
```

Exportar o modelo base para o diretório model/test

```sh
x whisper model export base model/test
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x whisper model ls](#x-whisper-model-ls) | Listar todos os modelos que podem ser descarregados |
| [x whisper model which](#x-whisper-model-which) | Consultar o local de armazenamento do modelo |
| [x whisper model download](#x-whisper-model-download) | Descarregar o modelo especificado |
| [x whisper model export](#x-whisper-model-export) | Exportar o modelo especificado |
| [x whisper model import](#x-whisper-model-import) | Importar o modelo especificado |
| [x whisper model rm](#x-whisper-model-rm) | Remover o modelo especificado |


### x whisper model ls

Listar todos os modelos que podem ser descarregados


- **Utilização**:

```sh
x whisper model ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Saída em formato JSON |
| `--csv` | Saída em formato CSV |


### x whisper model which

Consultar o local de armazenamento do modelo


- **Utilização**:

```sh
x whisper model which <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x whisper model download

Descarregar o modelo especificado


- **Utilização**:

```sh
x whisper model download <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |


### x whisper model export

Exportar o modelo especificado


- **Utilização**:

```sh
x whisper model export <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |
| `#2` | Caminho do ficheiro |


### x whisper model import

Importar o modelo especificado


- **Utilização**:

```sh
x whisper model import <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro |
| `#2` | Nome do modelo |


### x whisper model rm

Remover o modelo especificado


- **Utilização**:

```sh
x whisper model rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do modelo |
