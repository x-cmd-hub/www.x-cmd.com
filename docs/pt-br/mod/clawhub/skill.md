---
url: /pt-br/mod/clawhub/skill.md
---
# x clawhub skill

Gerenciamento de habilidades (pesquisar/obter/publicar/excluir/transferir)

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x clawhub skill explore](#x-clawhub-skill-explore) | Explorar as habilidades mais recentes |
| [x clawhub skill search](#x-clawhub-skill-search) | Pesquisar no mercado de habilidades do ClawHub |
| [x clawhub skill get](#x-clawhub-skill-get) | Ver detalhes da habilidade |
| [x clawhub skill versions](#x-clawhub-skill-versions) | Listar todas as versões de uma habilidade |
| [x clawhub skill version](#x-clawhub-skill-version) | Ver detalhes de uma versão específica |
| [x clawhub skill scan](#x-clawhub-skill-scan) | Obter os resultados da varredura de segurança da habilidade |
| [x clawhub skill file](#x-clawhub-skill-file) | Obter um arquivo de uma habilidade |
| [x clawhub skill moderate](#x-clawhub-skill-moderate) | Obter o status de moderação da habilidade |
| [x clawhub skill publish](#x-clawhub-skill-publish) | Publicar um pacote de habilidade (login necessário) |
| [x clawhub skill delete](#x-clawhub-skill-delete) | Excluir/restaurar uma habilidade (login necessário) |
| [x clawhub skill rename](#x-clawhub-skill-rename) | Renomear o slug da habilidade (login necessário) |
| [x clawhub skill merge](#x-clawhub-skill-merge) | Mesclar duas habilidades (login necessário) |
| [x clawhub skill transfer](#x-clawhub-skill-transfer) | Gerenciar a transferência de propriedade da habilidade (login necessário) |


### x clawhub skill explore

Explorar as habilidades mais recentes


- **Uso**:

```sh
x clawhub skill explore [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--limit`, `-n` | Número de resultados (1-200, por padrão: 25) |
| `--sort` | Ordem de classificação (padrão: newest) |
| `--cursor` | Cursor de paginação |
| `--non-suspicious-only` | Retornar apenas as habilidades revisadas |
| `--json` | Saída em formato JSON |


### x clawhub skill search

Pesquisar no mercado de habilidades do ClawHub


- **Uso**:

```sh
x clawhub skill search [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Termo de pesquisa |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--highlighted-only` | Retornar apenas as habilidades destacadas/recomendadas |
| `--non-suspicious-only` | Retornar apenas as habilidades revisadas |


### x clawhub skill get

Ver detalhes da habilidade


- **Uso**:

```sh
x clawhub skill get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da habilidade |


### x clawhub skill versions

Listar todas as versões de uma habilidade


- **Uso**:

```sh
x clawhub skill versions [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da habilidade |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--limit`, `-n` | Itens por página |
| `--cursor` | Cursor de paginação |


### x clawhub skill version

Ver detalhes de uma versão específica


- **Uso**:

```sh
x clawhub skill version <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da habilidade |
| `#2` | String de versão |


### x clawhub skill scan

Obter os resultados da varredura de segurança da habilidade


- **Uso**:

```sh
x clawhub skill scan [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da habilidade |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--version` | Especificar versão |
| `--tag` | Especificar etiqueta |


### x clawhub skill file

Obter um arquivo de uma habilidade


- **Uso**:

```sh
x clawhub skill file [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da habilidade |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--filepath` | Caminho do arquivo |
| `--version` | Especificar versão |
| `--tag` | Especificar etiqueta |


### x clawhub skill moderate

Obter o status de moderação da habilidade


- **Uso**:

```sh
x clawhub skill moderate <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da habilidade |


### x clawhub skill publish

Publicar um pacote de habilidade (login necessário)


- **Uso**:

```sh
x clawhub skill publish [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--slug` | Slug da habilidade |
| `--version` | String de versão |
| `--archive` | Caminho do arquivo compactado |


### x clawhub skill delete

Excluir/restaurar uma habilidade (login necessário)


- **Uso**:

```sh
x clawhub skill delete|undelete <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da habilidade |


### x clawhub skill rename

Renomear o slug da habilidade (login necessário)


- **Uso**:

```sh
x clawhub skill rename <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug atual |
| `#2` | Novo slug |


### x clawhub skill merge

Mesclar duas habilidades (login necessário)


- **Uso**:

```sh
x clawhub skill merge <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da habilidade de destino |
| `#2` | Slug da habilidade de origem |


### x clawhub skill transfer

Gerenciar a transferência de propriedade da habilidade (login necessário)


- **Exemplo**:

Iniciar a transferência da skill

```sh
x clawhub skill transfer init my-skill target-user
```

Aceitar a transferência da skill

```sh
x clawhub skill transfer accept my-skill
```

Ver transferências de entrada

```sh
x clawhub skill transfer incoming
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x clawhub skill transfer init](#x-clawhub-skill-transfer-init) | Iniciar a transferência de propriedade da skill |
| [x clawhub skill transfer accept](#x-clawhub-skill-transfer-accept) | Aceitar a transferência da skill |
| [x clawhub skill transfer reject](#x-clawhub-skill-transfer-reject) | Rejeitar a transferência da skill |
| [x clawhub skill transfer cancel](#x-clawhub-skill-transfer-cancel) | Cancelar a transferência da skill |
| [x clawhub skill transfer incoming](#x-clawhub-skill-transfer-incoming) | Listar transferências de entrada |
| [x clawhub skill transfer outgoing](#x-clawhub-skill-transfer-outgoing) | Listar transferências de saída |


### x clawhub skill transfer init

Iniciar a transferência de propriedade da skill


- **Uso**:

```sh
x clawhub skill transfer init|start <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |
| `#2` | Nome de usuário de destino |


### x clawhub skill transfer accept

Aceitar a transferência da skill


- **Uso**:

```sh
x clawhub skill transfer accept <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


### x clawhub skill transfer reject

Rejeitar a transferência da skill


- **Uso**:

```sh
x clawhub skill transfer reject <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


### x clawhub skill transfer cancel

Cancelar a transferência da skill


- **Uso**:

```sh
x clawhub skill transfer cancel <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


### x clawhub skill transfer incoming

Listar transferências de entrada


- **Uso**:

```sh
x clawhub skill transfer incoming
```

### x clawhub skill transfer outgoing

Listar transferências de saída


- **Uso**:

```sh
x clawhub skill transfer outgoing
```