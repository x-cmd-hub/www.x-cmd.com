---
url: /pt-pt/mod/clawhub/skill.md
---
# x clawhub skill

Gestão de skills (pesquisar/obter/publicar/eliminar/transferir)

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x clawhub skill explore](#x-clawhub-skill-explore) | Explorar as skills mais recentes |
| [x clawhub skill search](#x-clawhub-skill-search) | Pesquisar no mercado de skills do ClawHub |
| [x clawhub skill get](#x-clawhub-skill-get) | Ver detalhes da skill |
| [x clawhub skill versions](#x-clawhub-skill-versions) | Listar todas as versões de uma skill |
| [x clawhub skill version](#x-clawhub-skill-version) | Ver detalhes de uma versão específica |
| [x clawhub skill scan](#x-clawhub-skill-scan) | Obter os resultados da análise de segurança da skill |
| [x clawhub skill file](#x-clawhub-skill-file) | Obter um ficheiro de uma skill |
| [x clawhub skill moderate](#x-clawhub-skill-moderate) | Obter o estado de moderação da skill |
| [x clawhub skill publish](#x-clawhub-skill-publish) | Publicar um pacote de skill (requer início de sessão) |
| [x clawhub skill delete](#x-clawhub-skill-delete) | Eliminar/restaurar uma skill (requer início de sessão) |
| [x clawhub skill rename](#x-clawhub-skill-rename) | Mudar o nome do slug da skill (requer início de sessão) |
| [x clawhub skill merge](#x-clawhub-skill-merge) | Fundir duas skills (requer início de sessão) |
| [x clawhub skill transfer](#x-clawhub-skill-transfer) | Gerir a transferência de propriedade da skill (requer início de sessão) |


### x clawhub skill explore

Explorar as skills mais recentes


- **Utilização**:

```sh
x clawhub skill explore [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--limit`, `-n` | Número de resultados (1-200, por defeito: 25) |
| `--sort` | Ordem de classificação (predefinição: newest) |
| `--cursor` | Cursor de paginação |
| `--non-suspicious-only` | Devolver apenas as skills revistas |
| `--json` | Saída em formato JSON |


### x clawhub skill search

Pesquisar no mercado de skills do ClawHub


- **Utilização**:

```sh
x clawhub skill search [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Termo de pesquisa |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--highlighted-only` | Devolver apenas as skills em destaque/recomendadas |
| `--non-suspicious-only` | Devolver apenas as skills revistas |


### x clawhub skill get

Ver detalhes da skill


- **Utilização**:

```sh
x clawhub skill get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


### x clawhub skill versions

Listar todas as versões de uma skill


- **Utilização**:

```sh
x clawhub skill versions [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--limit`, `-n` | Itens por página |
| `--cursor` | Cursor de paginação |


### x clawhub skill version

Ver detalhes de uma versão específica


- **Utilização**:

```sh
x clawhub skill version <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |
| `#2` | String de versão |


### x clawhub skill scan

Obter os resultados da análise de segurança da skill


- **Utilização**:

```sh
x clawhub skill scan [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--version` | Especificar versão |
| `--tag` | Especificar etiqueta |


### x clawhub skill file

Obter um ficheiro de uma skill


- **Utilização**:

```sh
x clawhub skill file [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--filepath` | Caminho do ficheiro |
| `--version` | Especificar versão |
| `--tag` | Especificar etiqueta |


### x clawhub skill moderate

Obter o estado de moderação da skill


- **Utilização**:

```sh
x clawhub skill moderate <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


### x clawhub skill publish

Publicar um pacote de skill (requer início de sessão)


- **Utilização**:

```sh
x clawhub skill publish [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--slug` | Slug da skill |
| `--version` | String de versão |
| `--archive` | Caminho do ficheiro comprimido |


### x clawhub skill delete

Eliminar/restaurar uma skill (requer início de sessão)


- **Utilização**:

```sh
x clawhub skill delete|undelete <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


### x clawhub skill rename

Mudar o nome do slug da skill (requer início de sessão)


- **Utilização**:

```sh
x clawhub skill rename <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug atual |
| `#2` | Novo slug |


### x clawhub skill merge

Fundir duas skills (requer início de sessão)


- **Utilização**:

```sh
x clawhub skill merge <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill de destino |
| `#2` | Slug da skill de origem |


### x clawhub skill transfer

Gerir a transferência de propriedade da skill (requer início de sessão)


- **Exemplos**:

Iniciar a transferência da skill

```sh
x clawhub skill transfer init my-skill target-user
```

Aceitar a transferência da skill

```sh
x clawhub skill transfer accept my-skill
```

Ver transferências recebidas

```sh
x clawhub skill transfer incoming
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x clawhub skill transfer init](#x-clawhub-skill-transfer-init) | Iniciar a transferência de propriedade da skill |
| [x clawhub skill transfer accept](#x-clawhub-skill-transfer-accept) | Aceitar a transferência da skill |
| [x clawhub skill transfer reject](#x-clawhub-skill-transfer-reject) | Rejeitar a transferência da skill |
| [x clawhub skill transfer cancel](#x-clawhub-skill-transfer-cancel) | Cancelar a transferência da skill |
| [x clawhub skill transfer incoming](#x-clawhub-skill-transfer-incoming) | Listar transferências recebidas |
| [x clawhub skill transfer outgoing](#x-clawhub-skill-transfer-outgoing) | Listar transferências enviadas |


### x clawhub skill transfer init

Iniciar a transferência de propriedade da skill


- **Utilização**:

```sh
x clawhub skill transfer init|start <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |
| `#2` | Nome de utilizador de destino |


### x clawhub skill transfer accept

Aceitar a transferência da skill


- **Utilização**:

```sh
x clawhub skill transfer accept <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


### x clawhub skill transfer reject

Rejeitar a transferência da skill


- **Utilização**:

```sh
x clawhub skill transfer reject <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


### x clawhub skill transfer cancel

Cancelar a transferência da skill


- **Utilização**:

```sh
x clawhub skill transfer cancel <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da skill |


### x clawhub skill transfer incoming

Listar transferências recebidas


- **Utilização**:

```sh
x clawhub skill transfer incoming
```

### x clawhub skill transfer outgoing

Listar transferências enviadas


- **Utilização**:

```sh
x clawhub skill transfer outgoing
```