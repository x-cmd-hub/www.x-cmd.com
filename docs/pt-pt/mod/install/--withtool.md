---
url: /pt-pt/mod/install/--withtool.md
---
# x install --withtool

Instalar usando um gestor de pacotes especificado


::: tip Por predefinição, os métodos de instalação registados são consultados. Usa --direct para os ignorar e chamar o gestor de pacotes diretamente:
x install --withtool brew bun — consultar o método registado do brew para o bun

x install --withtool brew --direct bun — instalar o bun diretamente via brew
:::


## Exemplos

Instalar vim e bun usando o brew

```sh
x install --withtool brew vim bun
```

Imprimir os comandos de instalação de vim e bun via brew sem os executar

```sh
x install --withtool brew --printcmd vim bun
```

Instalar o bun diretamente via brew (ignorar métodos registados)

```sh
x install --withtool brew --direct bun
```

## Utilização

```sh
x install --withtool [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do gestor de pacotes (brew, apt, npm, pip, go, cargo, pixi, pkgx, etc.) |
| `#2` | Nome(s) do software a instalar |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--direct` | Ignorar os métodos registados e usar diretamente o gestor de pacotes para instalar |
| `--printcmd` | Imprimir o comando de instalação da ferramenta indicada sem o executar |
