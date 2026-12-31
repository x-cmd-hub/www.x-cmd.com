---
url: /pt-br/mod/install/--withtool.md
---
# x install --withtool

Instalar usando um gerenciador de pacotes especificado


::: tip Por padrão, os métodos de instalação registrados são consultados. Use --direct para ignorá-los e chamar o gerenciador de pacotes diretamente:
x install --withtool brew bun — consultar o método registrado do brew para o bun

x install --withtool brew --direct bun — instalar o bun diretamente via brew
:::


## Exemplo

Instalar vim e bun usando o brew

```sh
x install --withtool brew vim bun
```

Imprimir os comandos de instalação de vim e bun via brew sem executá-los

```sh
x install --withtool brew --printcmd vim bun
```

Instalar o bun diretamente via brew (ignorar métodos registrados)

```sh
x install --withtool brew --direct bun
```

## Uso

```sh
x install --withtool [FLAGS] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do gerenciador de pacotes (brew, apt, npm, pip, go, cargo, pixi, pkgx, etc.) |
| `#2` | Nome(s) do software a instalar |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--direct` | Ignorar os métodos registrados e usar diretamente o gerenciador de pacotes para instalar |
| `--printcmd` | Imprimir o comando de instalação da ferramenta indicada sem executá-lo |
