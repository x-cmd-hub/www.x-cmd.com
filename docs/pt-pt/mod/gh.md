---
url: /pt-pt/mod/gh.md
---
# x gh

Gerir o trabalho do GitHub a partir da linha de comandos


::: tip Obtém o token de acesso do GitHub: https://github.com/settings/tokens
- Em ambientes interativos podes usar `x gh init` para inicializar a configuração. A configuração será guardada localmente.
- Também é possível executar o comando `x gh --cfg token=<token>` para adicionar o token de acesso
:::


## Exemplos

Obter informações do utilizador atual

```sh
x gh user info
```

Interface interativa para mostrar os repositórios do utilizador atual

```sh
x gh repo app
```
## Introdução



O módulo gh é uma forma leve e eficiente de gerir os workflows do GitHub, criado pela equipa do x-cmd ao encapsular o módulo da GitHub CLI com Shell e AWK, fazendo uso da API do GitHub.


- Como um dos módulos dentro do x-cmd, o módulo gh oferece funcionalidade pronta para usar e completion de linha de comandos amigável.
- O design dos comandos do módulo gh segue os princípios da CLI do x-cmd, garantindo consistência com as outras ferramentas de CLI do x-cmd.
- Usando o sistema TUI do x-cmd, ele oferece uma interface interativa de linha de comandos consistente e amigável.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh repo](/pt-pt/mod/gh/repo.md) | gestão de repositórios |
| [x gh issue](/pt-pt/mod/gh/issue.md) | gestão de issues do repositório |
| [x gh pr](/pt-pt/mod/gh/pr.md) | gestão de pull requests do repositório |
| [x gh action](/pt-pt/mod/gh/action.md) | gestão de GitHub Actions |
| [x gh readme](/pt-pt/mod/gh/readme.md) | Descarregar o readme |
| [x gh codeurl](/pt-pt/mod/gh/codeurl.md) | Obter o URL de origem do GitHub |
| [x gh anyrun](/pt-pt/mod/gh/anyrun.md) | Executor de scripts serverless via GitHub Actions |
| [x gh package](/pt-pt/mod/gh/package.md) | gestão de GitHub Packages |
| [x gh secret](/pt-pt/mod/gh/secret.md) | gestão de GitHub Secrets |
| [x gh user](/pt-pt/mod/gh/user.md) | gestão de utilizadores |
| [x gh org](/pt-pt/mod/gh/org.md) | gestão de organizações |
| [x gh team](/pt-pt/mod/gh/team.md) | gestão de equipas |
| [x gh ddgo](/pt-pt/mod/gh/ddgo.md) | Pesquisar informações relacionadas ao GitHub usando o DuckDuckGo |
| [x gh ddgoai](/pt-pt/mod/gh/ddgoai.md) | Pesquisar informações relacionadas ao GitHub usando o DuckDuckGo e o módulo de IA |
| [x gh browse](/pt-pt/mod/gh/browse.md) | Abrir a origem do GitHub no navegador web |
| [x gh avatar](/pt-pt/mod/gh/avatar.md) | gestão do livro de endereços de utilizadores |
| [x gh init](/pt-pt/mod/gh/init.md) | Inicializar a configuração no modo interativo |
| [x gh wf](/pt-pt/mod/gh/wf.md) | atalho para `x gh action workflow` |
| [x gh run](/pt-pt/mod/gh/run.md) | atalho para `x gh action run` |
| [x gh art](/pt-pt/mod/gh/art.md) | atalho para `x gh action artifact` |
| [x gh notification](/pt-pt/mod/gh/notification.md) | gestão de notificações |
| [x gh cl](/pt-pt/mod/gh/cl.md) | atalho para `x gh repo clone` |
| [x gh search](/pt-pt/mod/gh/search.md) | pesquisar repositórios e tópicos |
