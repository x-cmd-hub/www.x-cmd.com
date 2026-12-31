---
url: /pt-br/mod/gddy.md
---
# x gddy

Gerenciar o site Godaddy por meio de comandos de terminal


::: tip Obtenha a chave de API e a chave secreta do Godaddy: https://developer.godaddy.com/keys
- No ambiente interativo você pode usar `x gddy init` para inicializar a configuração. A configuração será salva localmente.
- Também é possível executar o comando `x gddy --cfg key=<key> secret=<secret>` para adicionar um token de acesso.
- - Defina a chave e o segredo para o ambiente de produção
- x gddy &lt;subcmd&gt;, se subcmd não for um subcomando válido, subcmd será considerado um nome de domínio e o x verificará se está disponível
:::


## Exemplo

Listar todos os domínios da conta atual

```sh
x gddy domain ls
```

Verificar se o domínio google.com está disponível para compra

```sh
x gddy search google.com
```

Adicionar ao domínio especificado x-net.org um registro DNS chamado "hjj" com os dados "114.34.18.48"

```sh
x gddy domain record add --name hjj --data "114.34.18.48" x-net.org
```

Remover o registro DNS chamado "hjj" do domínio especificado x-net.org

```sh
x gddy domain record rm --name hjj  x-net.org
```

Remover o registro DNS chamado "hjj" do domínio especificado x-net.org

```sh
x gddy domain info x-net.org
```
## Introdução

O módulo gddy é um encapsulamento da API do Godaddy feito pelo X-CMD, implementado com posix shell, awk e curl.



## Visão geral dos recursos

O módulo gddy oferece principalmente funções usadas no dia a dia para consultar informações de domínio e gerenciar os registros DNS do domínio, incluindo adicionar, excluir e modificar configurações de DNS.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gddy domain](/pt-br/mod/gddy/domain.md) | Gerenciamento de domínios |
| [x gddy search](/pt-br/mod/gddy/search.md) | Determinar se o domínio especificado está disponível (são necessários pelo menos 20 domínios na conta para usar esta API) |
| [x gddy init](/pt-br/mod/gddy/init.md) | Inicializar a configuração |
| [x gddy --cfg](/pt-br/mod/gddy/--cfg.md) | Gerenciar a configuração do godaddy |
