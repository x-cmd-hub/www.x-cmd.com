---
url: /pt-br/mod/gt.md
---
# x gt

Gerencie o trabalho no Gitee a partir da linha de comando


::: tip Obtenha o token de acesso do Gitee: https://gitee.com/profile/personal_access_tokens
- No modo interativo, use `x gt init` para inicializar a configuração. A configuração será salva localmente.
- Execute o comando `x gt --cfg token=<token>` para adicionar um token de acesso.
:::


## Exemplo

Obter informações do usuário atual

```sh
x gt user info
```

UI interativa para mostrar os repositórios do usuário atual

```sh
x gt repo ls
```

Enviar um arquivo como anexo de release

```sh
x gt repo release attachment upload --repo <owner>/<repo> --release_id <release_id> <file_path>
```
## Introdução



O módulo gt é uma forma leve e eficiente de gerenciar os workflows do Gitee, criado pela equipe do x-cmd ao encapsular o módulo da Gitee CLI com Shell e AWK, fazendo uso da API do Gitee.


- Como um dos módulos dentro do x-cmd, o módulo gt oferece funcionalidade pronta para usar e completion de linha de comando amigável.
- O design dos comandos do módulo gt segue os princípios da CLI do x-cmd, garantindo consistência com as outras ferramentas de CLI do x-cmd.
- Usando o sistema TUI do x-cmd, ele oferece uma interface interativa de linha de comando consistente e amigável.

## Uso

```sh
x gt [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | O caminho do arquivo de configuração usado pelo comando atual |
| `--profile` &lt;name&gt; |  | O nome do perfil de configuração usado pelo comando atual |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--cur` | Gerenciamento dos valores padrão da sessão atual |
| `--cfg` | Gerenciamento da configuração do gt |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gt repo](/pt-br/mod/gt/repo.md) | Gerenciamento de repositórios |
| [x gt user](/pt-br/mod/gt/user.md) | Gerenciamento de usuários |
| [x gt org](/pt-br/mod/gt/org.md) | Gerenciamento de organizações |
| [x gt enterprise](/pt-br/mod/gt/enterprise.md) | Gerenciamento de empresas |
| [x gt issue](/pt-br/mod/gt/issue.md) | Gerenciamento de issues |
| [x gt pr](/pt-br/mod/gt/pr.md) | Gerenciamento de pull requests |
| [x gt notification](/pt-br/mod/gt/notification.md) | Gerenciamento de notificações |
| [x gt codeurl](/pt-br/mod/gt/codeurl.md) | Obter a URL de origem do Gitee |
| [x gt avatar](/pt-br/mod/gt/avatar.md) | Gerenciamento da agenda de endereços do usuário |
| [x gt init](/pt-br/mod/gt/init.md) | Inicializar a configuração no modo interativo |
| [x gt cl](/pt-br/mod/gt/cl.md) | Atalho para `x gt repo clone` |
