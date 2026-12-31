---
url: /pt-br/mod/claude/session.md
---
# x claude session

Gerenciar as sessões locais do Claude Code

## Exemplo

Iniciar o app FZF para navegar e gerenciar interativamente as sessões locais (alias de `x claude sess fz`)

```sh
x claude sess
```

Listar as sessões de todos os projetos em formato TSV

```sh
x claude sess ls -a -t
```

Pré-visualize a remoção de uma sessão sem realmente excluí-la

```sh
x claude sess rm --dry-run <sessionId>
```

Remover várias sessões locais especificadas

```sh
x claude sess rm <sessionId-1> <sessionId-n>
```

Pré-visualize uma sessão de forma concisa e legível

```sh
x claude sess preview <sessionId>
```

Extrair o conteúdo da sessão especificada para o diretório padrão

```sh
x claude sess extract --session <sessionId>
```

Extrair o conteúdo da sessão especificada para o diretório ./out

```sh
x claude sess extract --session <sessionId> --output ./out
```

Exportar os dados de sessão do projeto atual

```sh
x claude sess export
```

Exportar os dados de sessão do projeto atual para o arquivo backup.tar.gz

```sh
x claude sess export -p . -o backup.tar.gz
```

Exporte os dados de sessão do projeto atual e envie para o hub

```sh
x claude sess export -o -
```

Importar dados de sessão de backup.tar.gz para o projeto atual

```sh
x claude sess import backup.tar.gz
```

Importar dados de sessão de backup.tar.gz para o projeto especificado

```sh
x claude sess import -p /path/to/project backup.tar.gz
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x claude session fz](#x-claude-session-fz) | Iniciar o app FZF para navegar e gerenciar interativamente as sessões locais |
| [x claude session ls](#x-claude-session-ls) | Listar as sessões armazenadas localmente |
| [x claude session rm](#x-claude-session-rm) | Remover as sessões locais especificadas |
| [x claude session cat](#x-claude-session-cat) | Imprimir os dados de conversa de uma sessão especificada |
| [x claude session preview](#x-claude-session-preview) | Pré-visualize uma sessão de forma concisa e legível |
| [x claude session extract](#x-claude-session-extract) | Extrair o conteúdo da sessão em um diretório estruturado |
| [x claude session export](#x-claude-session-export) | Exportar os dados de sessão do projeto para um arquivo de backup |
| [x claude session import](#x-claude-session-import) | Importar dados de sessão de um arquivo de backup para o projeto |


### x claude session fz

Iniciar o app FZF para navegar e gerenciar interativamente as sessões locais


- **Uso**:

```sh
x claude session|sess fz
```

### x claude session ls

Listar as sessões armazenadas localmente


- **Uso**:

```sh
x claude session|sess ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--all`, `-a` | Liste as sessões de todos os projetos |
| `--project`, `-p` | Listar apenas as sessões do projeto atual |
| `--csv`, `-c` | Exibir resultados no formato CSV |
| `--tsv`, `-t` | Exibir os resultados no formato TSV |
| `--json`, `-j` | Exibir os resultados em formato JSON |


### x claude session rm

Remover as sessões locais especificadas


- **Uso**:

```sh
x claude session|sess rm [FLAGS] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | ID da sessão |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--forced`, `-f` | Forçar a remoção sem confirmação |
| `--dry-run` | Mostrar o que seria removido sem executar nenhuma remoção |


### x claude session cat

Imprimir os dados de conversa de uma sessão especificada


- **Uso**:

```sh
x claude session|sess cat [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da sessão |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--full` | Exibir a conversa completa |
| `--part` | Exibir apenas a primeira e a última interação |
| `--csv`, `-c` | Exibir resultados no formato CSV |
| `--tsv`, `-t` | Exibir os resultados no formato TSV |
| `--json`, `-j` | Exibir os resultados em formato JSON |


### x claude session preview

Pré-visualize uma sessão de forma concisa e legível


- **Uso**:

```sh
x claude session|sess preview [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da sessão |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--full` | Pré-visualizar a conversa completa |
| `--part` | Mostrar apenas a primeira e a última interação |


### x claude session extract

Extrair o conteúdo da sessão em um diretório estruturado


- **Uso**:

```sh
x claude session|sess extract [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--session` |  | Especificar o ID da sessão |
| `--output` |  | Especificar o caminho do diretório de saída (opcional) |


### x claude session export

Exportar os dados de sessão do projeto para um arquivo de backup


- **Uso**:

```sh
x claude session|sess export [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Especificar o caminho do projeto a exportar |
| `-o`, `--output` |  | Especificar o caminho do arquivo de saída, usar "-" para enviar ao hub |


### x claude session import

Importar dados de sessão de um arquivo de backup para o projeto


- **Uso**:

```sh
x claude session|sess import [OPTIONS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo de backup |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Especificar o caminho do projeto para o qual importar |
| `-i`, `--input` |  | Especificar o caminho do arquivo de backup de entrada |
