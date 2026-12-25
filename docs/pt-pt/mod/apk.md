---
url: /pt-pt/mod/apk.md
---
# x apk

Ferramenta de melhoria do comando Alpine Package Keeper (apk).

Disponibiliza interface interativa, gestão de mirrors, configurações de proxy, verificação de vulnerabilidades e mais.

## Exemplos

Usar a aplicação interativa para pesquisar todos os pacotes disponíveis

```sh
x apk
```

Definir o mirror da Universidade Tsinghua (TUNA) como fonte de mirrors do apk

```sh
x apk mirror set tuna
```

Listar as fontes de mirrors disponíveis

```sh
x apk mirror ls
```

Instalar o curl usando o apk

```sh
x apk install curl
```

Usar o OSV-Scanner para verificar vulnerabilidades existentes nas dependências dos pacotes de software instalados

```sh
x apk osv
```

Atualizar a lista de pacotes disponíveis

```sh
x apk update
```

## Utilização

```sh
x apk [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende os subcomandos ou opções do `apk` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x apk osv](/pt-pt/mod/apk/osv.md) | Usar o OSV-Scanner para verificar vulnerabilidades existentes nas dependências dos pacotes de software instalados |
| [x apk mirror](/pt-pt/mod/apk/mirror.md) | Definir o mirror do apk para debian/ubuntu |
| [x apk proxy](/pt-pt/mod/apk/proxy.md) | Mostrar ou alterar o proxy atual usado pelo apk |
| [x apk install](/pt-pt/mod/apk/install.md) | Instalar ferramentas de software (num ambiente interativo, é usada por predefinição a APP interativa) |
| [x apk fz](/pt-pt/mod/apk/fz.md) | Usar o fzf como interface interativa para selecionar as aplicações que pretendes instalar |
| [x apk ls](/pt-pt/mod/apk/ls.md) | Listar o software instalado |
| [x apk la](/pt-pt/mod/apk/la.md) | Listar o software instalável |
