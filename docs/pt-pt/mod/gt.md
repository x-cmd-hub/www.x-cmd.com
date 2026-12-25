---
url: /pt-pt/mod/gt.md
---
# x gt

Gere o trabalho no Gitee a partir da linha de comandos


::: tip Obtém o token de acesso do Gitee: https://gitee.com/profile/personal_access_tokens
- No modo interativo, usa `x gt init` para inicializar a configuração. A configuração será guardada localmente.
- Executa o comando `x gt --cfg token=<token>` para adicionar um token de acesso.
:::


## Exemplos

Obter informações do utilizador atual

```sh
x gt user info
```

UI interativa para mostrar os repositórios do utilizador atual

```sh
x gt repo ls
```

Carregar um ficheiro como anexo de release

```sh
x gt repo release attachment upload --repo <owner>/<repo> --release_id <release_id> <file_path>
```
## Introdução



O módulo gt é uma forma leve e eficiente de gerir os workflows do Gitee, criado pela equipa do x-cmd ao encapsular o módulo da Gitee CLI com Shell e AWK, fazendo uso da API do Gitee.


- Como um dos módulos dentro do x-cmd, o módulo gt oferece funcionalidade pronta para usar e completion de linha de comandos amigável.
- O design dos comandos do módulo gt segue os princípios da CLI do x-cmd, garantindo consistência com as outras ferramentas de CLI do x-cmd.
- Usando o sistema TUI do x-cmd, ele oferece uma interface interativa de linha de comandos consistente e amigável.

## Utilização

```sh
x gt [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | Gestão da configuração do gt |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt repo](/pt-pt/mod/gt/repo.md) | Gestão de repositórios |
| [x gt user](/pt-pt/mod/gt/user.md) | Gestão de utilizadores |
| [x gt org](/pt-pt/mod/gt/org.md) | Gestão de organizações |
| [x gt enterprise](/pt-pt/mod/gt/enterprise.md) | Gestão de empresas |
| [x gt issue](/pt-pt/mod/gt/issue.md) | Gestão de issues |
| [x gt pr](/pt-pt/mod/gt/pr.md) | Gestão de pull requests |
| [x gt notification](/pt-pt/mod/gt/notification.md) | Gestão de notificações |
| [x gt codeurl](/pt-pt/mod/gt/codeurl.md) | Obter o URL de origem do Gitee |
| [x gt avatar](/pt-pt/mod/gt/avatar.md) | Gestão do livro de endereços do utilizador |
| [x gt init](/pt-pt/mod/gt/init.md) | Inicializar a configuração no modo interativo |
| [x gt cl](/pt-pt/mod/gt/cl.md) | Atalho para `x gt repo clone` |
