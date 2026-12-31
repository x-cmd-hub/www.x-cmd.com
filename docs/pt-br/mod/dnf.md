---
url: /pt-br/mod/dnf.md
---
# x dnf

Melhorias do comando dnf

## Exemplo

Usar o aplicativo interativo para pesquisar todos os pacotes disponíveis

```sh
x dnf
```

Definir a fonte de espelho do dnf como o espelho da Aliyun

```sh
x dnf mirror set ali
```

Listar as fontes de espelho disponíveis

```sh
x dnf mirror ls
```

Instalar o curl usando o dnf

```sh
x dnf install curl
```

Definir o proxy usado pelo dnf

```sh
x dnf proxy use http://127.0.0.0:8888
```
## Introdução



O objetivo do módulo dnf é melhorar a experiência de usar o dnf na linha de comando. Isso se manifesta principalmente nos seguintes aspectos:


1. Interface interativa:
    - Oferece listas interativas suportadas pelo sistema para instalar pacotes, ajudando o usuário a buscar pacotes com facilidade e reduzindo erros de digitação.
    - Para os pacotes selecionados, o usuário pode escolher entre instalar, reinstalar ou ver as informações, entre outras ações.
2. Troca de mirror: o comando `dnf mirror` permite trocar rapidamente por um mirror dnf adequado, simplificando o processo tedioso de configuração e, com isso, melhorando a velocidade de download dos pacotes. (No momento, apenas Fedora e CentOS são suportados, com planos de apoiar mais distribuições no futuro).
3. Uso de proxy: oferece o comando proxy para dar mais flexibilidade ao usuário no gerenciamento das configurações de proxy do dnf.
4. Para os comandos que exigem permissões de root, encapsulamos o comando com o módulo sudo, dispensando o prefixo sudo e garantindo que todos os formatos de comando sigam `x dnf {subcmd}`. Naturalmente, quem não for root ainda precisa informar a senha do sudo ao executar esses comandos.

## Uso

```sh
x dnf [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende os subcomandos ou opções do `dnf` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x dnf fz](/pt-br/mod/dnf/fz.md) | Usar o fzf como interface interativa para selecionar os aplicativos que deseja instalar |
| [x dnf install](/pt-br/mod/dnf/install.md) | Instalar aplicativos usando o dnf |
| [x dnf mirror](/pt-br/mod/dnf/mirror.md) | Definir o espelho do dnf |
| [x dnf proxy](/pt-br/mod/dnf/proxy.md) | Exibir ou alterar o proxy atual usado pelo dnf |
