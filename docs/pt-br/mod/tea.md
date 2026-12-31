---
url: /pt-br/mod/tea.md
---
# x tea

Gerenciar o trabalho do gitea a partir da linha de comando


::: tip Obter o token de acesso do gitea: https://gitea.com/user/settings/applications
- No ambiente interativo você pode usar `x tea init` para inicializar a configuração. A configuração será salva localmente.
- Você também pode executar o comando `x tea --cfg token=<token>` para adicionar um token de acesso.
:::


## Uso

```sh
x tea [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Caminho do arquivo de configuração usado pelo comando atual |
| `--profile` &lt;name&gt; |  | Nome do perfil de configuração usado pelo comando atual |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--cur` | gerenciamento de valores padrão da sessão atual |
| `--cfg` | gerenciar a configuração do tea |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x tea ddgo](/pt-br/mod/tea/ddgo.md) | Pesquisar no Duckduckgo informações relacionadas ao gitea.com com palavras-chave |
| [x tea repo](/pt-br/mod/tea/repo.md) | gerenciamento de repositórios |
| [x tea issue](/pt-br/mod/tea/issue.md) | gerenciamento de issues do repositório |
| [x tea user](/pt-br/mod/tea/user.md) | gerenciamento de usuários |
| [x tea org](/pt-br/mod/tea/org.md) | gerenciamento de organizações |
| [x tea team](/pt-br/mod/tea/team.md) | gerenciamento de equipes |
| [x tea notification](/pt-br/mod/tea/notification.md) | gerenciamento de notificações |
| [x tea avatar](/pt-br/mod/tea/avatar.md) | gerenciamento da agenda de endereços de usuários |
| [x tea init](/pt-br/mod/tea/init.md) | Inicializar a configuração no modo interativo |
| [x tea cl](/pt-br/mod/tea/cl.md) | atalho para `x tea repo clone` |
