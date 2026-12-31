---
url: /pt-br/mod/apk.md
---
# x apk

Ferramenta de melhoria do comando Alpine Package Keeper (apk).

Fornece interface interativa, gerenciamento de espelhos, configurações de proxy, verificação de vulnerabilidades e mais.

## Exemplo

Usar o aplicativo interativo para pesquisar todos os pacotes disponíveis

```sh
x apk
```

Definir a fonte de espelhos do apk como o espelho da Universidade Tsinghua (TUNA)

```sh
x apk mirror set tuna
```

Listar as fontes de espelhos disponíveis

```sh
x apk mirror ls
```

Instalar o curl usando o apk

```sh
x apk install curl
```

Usar o OSV-Scanner para verificar vulnerabilidades existentes nas dependências de pacotes de software instalados

```sh
x apk osv
```

Atualizar a lista de pacotes disponíveis

```sh
x apk update
```

## Uso

```sh
x apk [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende os subcomandos ou opções do `apk` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x apk osv](/pt-br/mod/apk/osv.md) | Usar o OSV-Scanner para verificar vulnerabilidades existentes nas dependências de pacotes de software instalados |
| [x apk mirror](/pt-br/mod/apk/mirror.md) | Definir o espelho do apk para debian/ubuntu |
| [x apk proxy](/pt-br/mod/apk/proxy.md) | Exibir ou alterar o proxy atual usado pelo apk |
| [x apk install](/pt-br/mod/apk/install.md) | Instalar ferramentas de software (em um ambiente interativo, o APP interativo é usado por padrão) |
| [x apk fz](/pt-br/mod/apk/fz.md) | Usar o fzf como interface interativa para selecionar os aplicativos que deseja instalar |
| [x apk ls](/pt-br/mod/apk/ls.md) | Listar os softwares instalados |
| [x apk la](/pt-br/mod/apk/la.md) | Listar os softwares instaláveis |
