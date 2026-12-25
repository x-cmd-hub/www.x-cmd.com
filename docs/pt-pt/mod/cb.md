---
url: /pt-pt/mod/cb.md
---
# x cb

O teu companheiro de linha de comandos para o Codeberg.


::: tip Obtém o token de acesso do Codeberg: https://codeberg.org/user/settings/applications
- No ambiente interativo, usa `x cb init` para inicializar a configuração. A configuração será guardada localmente.
- Executa o comando `x cb --cfg token=<token>` para adicionar um token de acesso.
:::


## Utilização

```sh
x cb [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | Gerir a configuração do cb |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cb ddgo](/pt-pt/mod/cb/ddgo.md) | Pesquisar no Duckduckgo informações relacionadas com codeberg.org através de palavras-chave |
| [x cb repo](/pt-pt/mod/cb/repo.md) | Gestão de repositórios |
| [x cb issue](/pt-pt/mod/cb/issue.md) | Gestão de issues do repositório |
| [x cb user](/pt-pt/mod/cb/user.md) | Gestão de utilizadores |
| [x cb org](/pt-pt/mod/cb/org.md) | Gestão de organizações |
| [x cb team](/pt-pt/mod/cb/team.md) | Gestão de equipas |
| [x cb notification](/pt-pt/mod/cb/notification.md) | Gestão de notificações |
| [x cb codeurl](/pt-pt/mod/cb/codeurl.md) | Obter a URL de origem do Codeberg |
| [x cb avatar](/pt-pt/mod/cb/avatar.md) | Gestão do livro de endereços de utilizadores |
| [x cb init](/pt-pt/mod/cb/init.md) | Inicializar a configuração no modo interativo |
| [x cb cl](/pt-pt/mod/cb/cl.md) | atalho para `x cb repo clone` |
| [x cb pr](/pt-pt/mod/cb/pr.md) | Gestão de pull requests do repositório |
