---
url: /pt-br/mod/cd/cookbook-4.md
---

# x cd (4) - Alias de diretório

## Definindo um alias de diretório

`c -r <...>` é uma forma abreviada do comando `x cd --relm <...>`.

Use o comando a seguir para definir o alias de diretório `xcbin` apontando para o diretório `~/.x-cmd.root/bin`.

```sh
c -r set xcbin ~/.x-cmd.root/bin
```

## Usando um alias de diretório

De modo geral, se um caminho começa com dois pontos `:`, isso indica o uso de um alias de diretório.

Por exemplo, usando o **alias de diretório `xcbin`** definido no Exemplo 1 para saltar para o diretório `~/.x-cmd.root/bin`.

```sh
c :xcbin
```

## Listando os aliases de diretório existentes

Em um cenário interativo, o **x-cmd** oferece um APP interativo que permite buscar e ver rapidamente os aliases de diretório existentes.

```sh
c -r ls
```

Depois de selecionar uma opção no APP interativo e apertar Enter, um menu com mais operações é apresentado, como ir para a pasta correspondente, excluir o alias de diretório etc.

## Excluindo um alias de diretório

Exclua o alias de diretório `xcbin` definido no Exemplo 1.

```sh
c -r rm xcbin
```
