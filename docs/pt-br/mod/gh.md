---
url: /pt-br/mod/gh.md
---
# x gh

Gerenciar o trabalho do GitHub a partir da linha de comando


::: tip Obtenha o token de acesso do GitHub: https://github.com/settings/tokens
- Em ambientes interativos você pode usar `x gh init` para inicializar a configuração. A configuração será salva localmente.
- Também é possível executar o comando `x gh --cfg token=<token>` para adicionar o token de acesso
:::


## Exemplo

Obter informações do usuário atual

```sh
x gh user info
```

Interface interativa para mostrar os repositórios do usuário atual

```sh
x gh repo app
```
## Introdução



O módulo gh é uma forma leve e eficiente de gerenciar os workflows do GitHub, criado pela equipe do x-cmd ao encapsular o módulo da GitHub CLI com Shell e AWK, fazendo uso da API do GitHub.


- Como um dos módulos dentro do x-cmd, o módulo gh oferece funcionalidade pronta para usar e completion de linha de comando amigável.
- O design dos comandos do módulo gh segue os princípios da CLI do x-cmd, garantindo consistência com as outras ferramentas de CLI do x-cmd.
- Usando o sistema TUI do x-cmd, ele oferece uma interface interativa de linha de comando consistente e amigável.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh repo](/pt-br/mod/gh/repo.md) | gerenciamento de repositórios |
| [x gh issue](/pt-br/mod/gh/issue.md) | gerenciamento de issues do repositório |
| [x gh pr](/pt-br/mod/gh/pr.md) | gerenciamento de pull requests do repositório |
| [x gh action](/pt-br/mod/gh/action.md) | gerenciamento de GitHub Actions |
| [x gh readme](/pt-br/mod/gh/readme.md) | Baixar o readme |
| [x gh codeurl](/pt-br/mod/gh/codeurl.md) | Obter a URL de origem do GitHub |
| [x gh anyrun](/pt-br/mod/gh/anyrun.md) | Executor de scripts sem servidor via GitHub Actions |
| [x gh package](/pt-br/mod/gh/package.md) | gerenciamento de GitHub Packages |
| [x gh secret](/pt-br/mod/gh/secret.md) | gerenciamento de GitHub Secrets |
| [x gh user](/pt-br/mod/gh/user.md) | gerenciamento de usuários |
| [x gh org](/pt-br/mod/gh/org.md) | gerenciamento de organizações |
| [x gh team](/pt-br/mod/gh/team.md) | gerenciamento de equipes |
| [x gh ddgo](/pt-br/mod/gh/ddgo.md) | Pesquisar informações relacionadas ao GitHub usando o DuckDuckGo |
| [x gh ddgoai](/pt-br/mod/gh/ddgoai.md) | Pesquisar informações relacionadas ao GitHub usando o DuckDuckGo e o módulo de IA |
| [x gh browse](/pt-br/mod/gh/browse.md) | Abrir a origem do GitHub no navegador da web |
| [x gh avatar](/pt-br/mod/gh/avatar.md) | gerenciamento da agenda de endereços de usuários |
| [x gh init](/pt-br/mod/gh/init.md) | Inicializar a configuração no modo interativo |
| [x gh wf](/pt-br/mod/gh/wf.md) | atalho para `x gh action workflow` |
| [x gh run](/pt-br/mod/gh/run.md) | atalho para `x gh action run` |
| [x gh art](/pt-br/mod/gh/art.md) | atalho para `x gh action artifact` |
| [x gh notification](/pt-br/mod/gh/notification.md) | gerenciamento de notificações |
| [x gh cl](/pt-br/mod/gh/cl.md) | atalho para `x gh repo clone` |
| [x gh search](/pt-br/mod/gh/search.md) | pesquisar repositórios e tópicos |
