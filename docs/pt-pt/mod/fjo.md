---
url: /pt-pt/mod/fjo.md
---
# x fjo

Gerir o trabalho do forgejo pela linha de comandos


::: tip Em ambientes interativos, usa `x fjo init` para inicializar a configuração, que será guardada localmente
Também é possível executar o comando `x fjo --cfg token=<token>` para adicionar um token de acesso
:::


## Utilização

```sh
x fjo [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | Gerir a configuração do fjo |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x fjo repo](/pt-pt/mod/fjo/repo.md) | Gestão de repositórios |
| [x fjo issue](/pt-pt/mod/fjo/issue.md) | Gestão de issues do repositório |
| [x fjo user](/pt-pt/mod/fjo/user.md) | Gestão de utilizadores |
| [x fjo org](/pt-pt/mod/fjo/org.md) | Gestão de organizações |
| [x fjo team](/pt-pt/mod/fjo/team.md) | Gestão de equipas |
| [x fjo notification](/pt-pt/mod/fjo/notification.md) | Gestão de notificações |
| [x fjo avatar](/pt-pt/mod/fjo/avatar.md) | Gestão do livro de endereços do utilizador |
| [x fjo init](/pt-pt/mod/fjo/init.md) | Inicializar a configuração no modo interativo |
| [x fjo cl](/pt-pt/mod/fjo/cl.md) | atalho para `x fjo repo clone` |
| [x fjo pr](/pt-pt/mod/fjo/pr.md) | Gestão de pull requests do repositório |
