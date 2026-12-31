---
url: /pt-br/mod/fjo.md
---
# x fjo

Gerenciar o trabalho do forgejo pela linha de comando


::: tip Em ambientes interativos, use `x fjo init` para inicializar a configuração, que será salva localmente
Também é possível executar o comando `x fjo --cfg token=<token>` para adicionar um token de acesso
:::


## Uso

```sh
x fjo [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | O caminho do arquivo de configuração usado pelo comando atual |
| `--profile` &lt;name&gt; |  | O nome do perfil de configuração usado pelo comando atual |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--cur` | Gerenciamento de valores padrão da sessão atual |
| `--cfg` | Gerenciar a configuração do fjo |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x fjo repo](/pt-br/mod/fjo/repo.md) | Gerenciamento de repositórios |
| [x fjo issue](/pt-br/mod/fjo/issue.md) | Gerenciamento de issues do repositório |
| [x fjo user](/pt-br/mod/fjo/user.md) | Gerenciamento de usuários |
| [x fjo org](/pt-br/mod/fjo/org.md) | Gerenciamento de organizações |
| [x fjo team](/pt-br/mod/fjo/team.md) | Gerenciamento de equipes |
| [x fjo notification](/pt-br/mod/fjo/notification.md) | Gerenciamento de notificações |
| [x fjo avatar](/pt-br/mod/fjo/avatar.md) | Gerenciamento da agenda de endereços do usuário |
| [x fjo init](/pt-br/mod/fjo/init.md) | Inicializar a configuração no modo interativo |
| [x fjo cl](/pt-br/mod/fjo/cl.md) | atalho para `x fjo repo clone` |
| [x fjo pr](/pt-br/mod/fjo/pr.md) | Gerenciamento de pull requests do repositório |
