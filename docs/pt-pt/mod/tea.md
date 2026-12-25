---
url: /pt-pt/mod/tea.md
---
# x tea

Gerir o trabalho do gitea a partir da linha de comandos


::: tip Obter o token de acesso do gitea: https://gitea.com/user/settings/applications
- No ambiente interativo podes usar `x tea init` para inicializar a configuração. A configuração será guardada localmente.
- Também podes executar o comando `x tea --cfg token=<token>` para adicionar um token de acesso.
:::


## Utilização

```sh
x tea [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Caminho do ficheiro de configuração usado pelo comando atual |
| `--profile` &lt;name&gt; |  | Nome do perfil de configuração usado pelo comando atual |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--cur` | gestão de valores predefinidos da sessão atual |
| `--cfg` | gerir a configuração do tea |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tea ddgo](/pt-pt/mod/tea/ddgo.md) | Pesquisar no Duckduckgo informações relacionadas com o gitea.com com palavras-chave |
| [x tea repo](/pt-pt/mod/tea/repo.md) | gestão de repositórios |
| [x tea issue](/pt-pt/mod/tea/issue.md) | gestão de issues do repositório |
| [x tea user](/pt-pt/mod/tea/user.md) | gestão de utilizadores |
| [x tea org](/pt-pt/mod/tea/org.md) | gestão de organizações |
| [x tea team](/pt-pt/mod/tea/team.md) | gestão de equipas |
| [x tea notification](/pt-pt/mod/tea/notification.md) | gestão de notificações |
| [x tea avatar](/pt-pt/mod/tea/avatar.md) | gestão do livro de endereços de utilizadores |
| [x tea init](/pt-pt/mod/tea/init.md) | Inicializar a configuração no modo interativo |
| [x tea cl](/pt-pt/mod/tea/cl.md) | atalho para `x tea repo clone` |
