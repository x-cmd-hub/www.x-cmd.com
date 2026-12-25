---
url: /pt-pt/mod/dnf.md
---
# x dnf

Melhorias do comando dnf

## Exemplos

Usar a aplicação interativa para pesquisar todos os pacotes disponíveis

```sh
x dnf
```

Definir a fonte de espelho do dnf como o espelho da Aliyun

```sh
x dnf mirror set ali
```

Listar as fontes de mirror disponíveis

```sh
x dnf mirror ls
```

Instalar o curl com o dnf

```sh
x dnf install curl
```

Definir o proxy usado pelo dnf

```sh
x dnf proxy use http://127.0.0.0:8888
```
## Introdução



O objetivo do módulo dnf é melhorar a experiência de usar o dnf na linha de comandos. Isso manifesta-se principalmente nos seguintes aspetos:


1. Interface interativa:
    - Oferece listas interativas compatíveis pelo sistema para instalar pacotes, ajudando o utilizador a procurar pacotes com facilidade e reduzindo erros de digitação.
    - Para os pacotes selecionados, o utilizador pode escolher entre instalar, reinstalar ou ver as informações, entre outras ações.
2. Troca de mirror: o comando `dnf mirror` permite trocar rapidamente por um mirror dnf adequado, simplificando o processo tedioso de configuração e, com isso, melhorando a velocidade de download dos pacotes. (No momento, apenas Fedora e CentOS são compatíveis, com planos de apoiar mais distribuições no futuro).
3. Uso de proxy: oferece o comando proxy para dar mais flexibilidade ao utilizador na gestão das configurações de proxy do dnf.
4. Para os comandos que exigem permissões de root, encapsulamos o comando com o módulo sudo, dispensando o prefixo sudo e garantindo que todos os formatos de comando sigam `x dnf {subcmd}`. Naturalmente, quem não for root ainda precisa de informar a palavra-passe do sudo ao executar esses comandos.

## Utilização

```sh
x dnf [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende os subcomandos ou opções do `dnf` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x dnf fz](/pt-pt/mod/dnf/fz.md) | Usar o fzf como interface interativa para selecionar as aplicações que pretendes instalar |
| [x dnf install](/pt-pt/mod/dnf/install.md) | Instalar aplicações com o dnf |
| [x dnf mirror](/pt-pt/mod/dnf/mirror.md) | Definir o espelho do dnf |
| [x dnf proxy](/pt-pt/mod/dnf/proxy.md) | Apresentar ou alterar o proxy atual usado pelo dnf |
