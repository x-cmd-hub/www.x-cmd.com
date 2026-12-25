---
url: /pt-pt/mod/claude/session.md
---
# x claude session

Gerir as sessões locais do Claude Code

## Exemplos

Iniciar a aplicação FZF para navegar e gerir interativamente as sessões locais (alias de `x claude sess fz`)

```sh
x claude sess
```

Listar as sessões de todos os projetos em formato TSV

```sh
x claude sess ls -a -t
```

Pré-visualiza a remoção de uma sessão sem a eliminar realmente

```sh
x claude sess rm --dry-run <sessionId>
```

Remover várias sessões locais especificadas

```sh
x claude sess rm <sessionId-1> <sessionId-n>
```

Pré-visualiza uma sessão de forma concisa e legível

```sh
x claude sess preview <sessionId>
```

Extrair o conteúdo da sessão especificada para o diretório predefinido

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

Exportar os dados de sessão do projeto atual para o ficheiro backup.tar.gz

```sh
x claude sess export -p . -o backup.tar.gz
```

Exporta os dados de sessão do projeto atual e envia-os para o hub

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claude session fz](#x-claude-session-fz) | Iniciar a aplicação FZF para navegar e gerir interativamente as sessões locais |
| [x claude session ls](#x-claude-session-ls) | Listar as sessões armazenadas localmente |
| [x claude session rm](#x-claude-session-rm) | Remover as sessões locais especificadas |
| [x claude session cat](#x-claude-session-cat) | Imprimir os dados de conversa de uma sessão especificada |
| [x claude session preview](#x-claude-session-preview) | Pré-visualiza uma sessão de forma concisa e legível |
| [x claude session extract](#x-claude-session-extract) | Extrair o conteúdo da sessão para um diretório estruturado |
| [x claude session export](#x-claude-session-export) | Exportar os dados de sessão do projeto para um ficheiro de cópia de segurança |
| [x claude session import](#x-claude-session-import) | Importar dados de sessão de um ficheiro de cópia de segurança para o projeto |


### x claude session fz

Iniciar a aplicação FZF para navegar e gerir interativamente as sessões locais


- **Utilização**:

```sh
x claude session|sess fz
```

### x claude session ls

Listar as sessões armazenadas localmente


- **Utilização**:

```sh
x claude session|sess ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--all`, `-a` | Lista as sessões de todos os projetos |
| `--project`, `-p` | Listar apenas as sessões do projeto atual |
| `--csv`, `-c` | Apresentar resultados no formato CSV |
| `--tsv`, `-t` | Apresentar os resultados no formato TSV |
| `--json`, `-j` | Apresentar os resultados em formato JSON |


### x claude session rm

Remover as sessões locais especificadas


- **Utilização**:

```sh
x claude session|sess rm [FLAGS] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | ID da sessão |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--forced`, `-f` | Forçar a remoção sem confirmação |
| `--dry-run` | Mostrar o que seria removido sem executar qualquer remoção |


### x claude session cat

Imprimir os dados de conversa de uma sessão especificada


- **Utilização**:

```sh
x claude session|sess cat [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da sessão |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--full` | Apresentar a conversa completa |
| `--part` | Apresentar apenas a primeira e a última interação |
| `--csv`, `-c` | Apresentar resultados no formato CSV |
| `--tsv`, `-t` | Apresentar os resultados no formato TSV |
| `--json`, `-j` | Apresentar os resultados em formato JSON |


### x claude session preview

Pré-visualiza uma sessão de forma concisa e legível


- **Utilização**:

```sh
x claude session|sess preview [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da sessão |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--full` | Pré-visualizar a conversa completa |
| `--part` | Mostrar apenas a primeira e a última interação |


### x claude session extract

Extrair o conteúdo da sessão para um diretório estruturado


- **Utilização**:

```sh
x claude session|sess extract [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--session` |  | Especificar o ID da sessão |
| `--output` |  | Especificar o caminho do diretório de saída (opcional) |


### x claude session export

Exportar os dados de sessão do projeto para um ficheiro de cópia de segurança


- **Utilização**:

```sh
x claude session|sess export [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Especificar o caminho do projeto a exportar |
| `-o`, `--output` |  | Especificar o caminho do ficheiro de saída, usar "-" para enviar ao hub |


### x claude session import

Importar dados de sessão de um ficheiro de cópia de segurança para o projeto


- **Utilização**:

```sh
x claude session|sess import [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro de cópia de segurança |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Especificar o caminho do projeto para o qual importar |
| `-i`, `--input` |  | Especificar o caminho do ficheiro de cópia de segurança de entrada |
