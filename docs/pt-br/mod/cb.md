---
url: /pt-br/mod/cb.md
---
# x cb

Seu companheiro de linha de comando para o Codeberg.


::: tip Obtenha o token de acesso do Codeberg: https://codeberg.org/user/settings/applications
- No ambiente interativo, use `x cb init` para inicializar a configuração. A configuração será salva localmente.
- Execute o comando `x cb --cfg token=<token>` para adicionar um token de acesso.
:::


## Uso

```sh
x cb [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | Gerenciar a configuração do cb |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cb ddgo](/pt-br/mod/cb/ddgo.md) | Pesquisar no Duckduckgo informações relacionadas ao codeberg.org com palavras-chave |
| [x cb repo](/pt-br/mod/cb/repo.md) | Gerenciamento de repositórios |
| [x cb issue](/pt-br/mod/cb/issue.md) | Gerenciamento de issues do repositório |
| [x cb user](/pt-br/mod/cb/user.md) | Gerenciamento de usuários |
| [x cb org](/pt-br/mod/cb/org.md) | Gerenciamento de organizações |
| [x cb team](/pt-br/mod/cb/team.md) | Gerenciamento de equipes |
| [x cb notification](/pt-br/mod/cb/notification.md) | Gerenciamento de notificações |
| [x cb codeurl](/pt-br/mod/cb/codeurl.md) | Obter a URL de origem do Codeberg |
| [x cb avatar](/pt-br/mod/cb/avatar.md) | Gerenciamento da agenda de endereços de usuários |
| [x cb init](/pt-br/mod/cb/init.md) | Inicializar a configuração no modo interativo |
| [x cb cl](/pt-br/mod/cb/cl.md) | atalho para `x cb repo clone` |
| [x cb pr](/pt-br/mod/cb/pr.md) | Gerenciamento de pull requests do repositório |
