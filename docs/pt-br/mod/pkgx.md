---
url: /pt-br/mod/pkgx.md
---
# x pkgx

pkgx é um Universal Tool Runner independente e leve que ajuda desenvolvedores a obter e executar diretamente qualquer ferramenta de código aberto, sem necessidade de instalação ou configuração prévia.

Ele busca resolver os problemas de "versionamento" e "disponibilidade imediata" no ambiente de desenvolvimento, e seu site oficial é https://pkgx.dev/

## Exemplo

Usar o aplicativo interativo para pesquisar todos os pacotes disponíveis, equivalente a `x pkgx ls`

```sh
x pkgx
```

Usar o software bun sem instalá-lo ou registrá-lo no sistema e sem modificar o PATH

```sh
x pkgx bun --eval 'console.log("hello world")'
```

Adicionar fzf ao ambiente de execução atual para que o comando fzf possa ser executado diretamente

```sh
eval "$(x pkgx +fzf)"
```

Equivalente ao comando 'pkgx --help'

```sh
x pkgx -- --help
```

## Uso

```sh
x pkgx [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende os subcomandos ou opções do `pkgx` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pkgx --install](/pt-br/mod/pkgx/--install.md) | Instalar a versão especificada do pkgx |
| [x pkgx --uninstall](/pt-br/mod/pkgx/--uninstall.md) | Desinstalar o pkgx |
| [x pkgx --activate](/pt-br/mod/pkgx/--activate.md) | Ativar o pkgx |
| [x pkgx --deactivate](/pt-br/mod/pkgx/--deactivate.md) | Desativar o pkgx |
| [x pkgx --upgrade](/pt-br/mod/pkgx/--upgrade.md) | Atualizar o pkgx para a versão mais recente. |
| [x pkgx ddgo](/pt-br/mod/pkgx/ddgo.md) | Pesquisar o conteúdo especificado no site docs.pkgx.sh |
| [x pkgx ls](/pt-br/mod/pkgx/ls.md) | Listar os pacotes suportados pelo pkgx |
| [x pkgx --](/pt-br/mod/pkgx/--.md) | Executar diretamente o comando pkgx |
