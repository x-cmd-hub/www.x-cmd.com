---
url: /pt-pt/mod/pkgx.md
---
# x pkgx

pkgx é um Universal Tool Runner independente e leve que ajuda os programadores a obter e executar diretamente qualquer ferramenta de código aberto, sem necessidade de instalação ou configuração prévia.

Procura resolver os problemas de "gestão de versões" e "disponibilidade imediata" no ambiente de desenvolvimento, e o seu site oficial é https://pkgx.dev/

## Exemplos

Usar a aplicação interativa para pesquisar todos os pacotes disponíveis, equivalente a `x pkgx ls`

```sh
x pkgx
```

Usar o software bun sem o instalar ou registar no sistema e sem modificar o PATH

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

## Utilização

```sh
x pkgx [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende os subcomandos ou opções do `pkgx` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pkgx --install](/pt-pt/mod/pkgx/--install.md) | Instalar a versão especificada do pkgx |
| [x pkgx --uninstall](/pt-pt/mod/pkgx/--uninstall.md) | Desinstalar o pkgx |
| [x pkgx --activate](/pt-pt/mod/pkgx/--activate.md) | Ativar o pkgx |
| [x pkgx --deactivate](/pt-pt/mod/pkgx/--deactivate.md) | Desativar o pkgx |
| [x pkgx --upgrade](/pt-pt/mod/pkgx/--upgrade.md) | Atualizar o pkgx para a versão mais recente. |
| [x pkgx ddgo](/pt-pt/mod/pkgx/ddgo.md) | Pesquisar o conteúdo especificado no site docs.pkgx.sh |
| [x pkgx ls](/pt-pt/mod/pkgx/ls.md) | Listar os pacotes suportados pelo pkgx |
| [x pkgx --](/pt-pt/mod/pkgx/--.md) | Executar diretamente o comando pkgx |
