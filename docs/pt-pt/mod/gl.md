---
url: /pt-pt/mod/gl.md
---
# x gl

Gerir o trabalho do GitLab pela linha de comandos


::: tip Obter o token de acesso do GitLab: https://gitlab.com/-/profile/personal_access_tokens
- No modo interativo, usa `x gl --init` para inicializar a configuração. A configuração será guardada localmente.
- Executa o comando `x gl --cfg token=<token>` para adicionar um token de acesso.
:::


## Utilização

```sh
x gl [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | O caminho do ficheiro de configuração usado pelo comando atual |
| `--profile` &lt;name&gt; |  | O nome do perfil de configuração usado pelo comando atual |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--cur` | Gestão dos valores predefinidos da sessão atual |
| `--cfg` | Gerir a configuração do gl |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl repo](/pt-pt/mod/gl/repo.md) | Gestão de repositórios |
| [x gl issue](/pt-pt/mod/gl/issue.md) | Gestão de issues |
| [x gl user](/pt-pt/mod/gl/user.md) | Gestão de utilizadores |
| [x gl group](/pt-pt/mod/gl/group.md) | Gestão de grupos |
| [x gl deploy](/pt-pt/mod/gl/deploy.md) | Gestão de implementações |
| [x gl snippet](/pt-pt/mod/gl/snippet.md) | Gestão de fragmentos de código |
| [x gl subgroup](/pt-pt/mod/gl/subgroup.md) | Gestão de subgrupos |
| [x gl avatar](/pt-pt/mod/gl/avatar.md) | Gestão do catálogo de endereços de utilizadores |
| [x gl codeurl](/pt-pt/mod/gl/codeurl.md) | Obter a URL de origem do GitLab |
| [x gl init](/pt-pt/mod/gl/init.md) | Inicializar a configuração no modo interativo |
| [x gl cl](/pt-pt/mod/gl/cl.md) | atalho para `x gl repo clone` |
| [x gl ddgo](/pt-pt/mod/gl/ddgo.md) | Pesquisar informações relacionadas ao GitLab usando DuckDuckGo |
| [x gl mr](/pt-pt/mod/gl/mr.md) | atalho para `x gl repo mr` |
