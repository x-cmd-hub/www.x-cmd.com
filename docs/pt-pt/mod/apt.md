---
url: /pt-pt/mod/apt.md
---
# x apt

Ferramenta de melhoria do comando apt do Debian/Ubuntu.

Disponibiliza interface interativa, gestão de mirrors, configurações de proxy, verificação de vulnerabilidades e muito mais.

Encapsula comandos que exigem privilégios sudo para garantir o formato unificado `x apt <subcmd>`.

## Exemplos

Usar a aplicação interativa para pesquisar todos os pacotes disponíveis

```sh
x apt
```

Definir o mirror da Universidade Tsinghua (TUNA) como fonte de mirror do apt

```sh
x apt mirror set tuna
```

Listar as fontes de mirror disponíveis

```sh
x apt mirror ls
```

Instalar o curl usando o apt

```sh
x apt install curl
```

Usar o OSV-Scanner para verificar vulnerabilidades existentes nas dependências dos pacotes de software instalados

```sh
x apt osv
```

Atualizar a lista de pacotes disponíveis

```sh
x apt update
```

## Utilização

```sh
x apt [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende os subcomandos ou opções do `apt` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x apt osv](/pt-pt/mod/apt/osv.md) | Usar o OSV-Scanner para verificar vulnerabilidades existentes nas dependências dos pacotes de software instalados |
| [x apt mirror](/pt-pt/mod/apt/mirror.md) | Definir o mirror do apt para Debian/Ubuntu |
| [x apt proxy](/pt-pt/mod/apt/proxy.md) | Mostrar ou alterar o proxy atual usado pelo apt |
| [x apt fz](/pt-pt/mod/apt/fz.md) | Usar o fzf como interface interativa para selecionar as aplicações que pretendes instalar |
| [x apt install](/pt-pt/mod/apt/install.md) | Instalar software ou aplicações |
| [x apt ls](/pt-pt/mod/apt/ls.md) | Listar o software instalado |
| [x apt la](/pt-pt/mod/apt/la.md) | Listar o software instalável, equivalente a `x apt ls -A` |
