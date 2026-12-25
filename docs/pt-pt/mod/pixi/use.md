---
url: /pt-pt/mod/pixi/use.md
---
# x pixi use

Gestão de pacotes de software no ambiente do utilizador. Por defeito, equivale a executar `x pixi use add <pkg> [pkg...]` ou `pixi global install <pkg> [pkg...]`.

## Exemplos

Instalar o jq no ambiente do utilizador. Equivalente a `pixi global install jq`

```sh
x pixi use jq
```

Instalar o shell fish e o jq no ambiente do utilizador. Equivalente a `pixi global install fish jq`

```sh
x pixi use fish jq
```

Desinstalar o pacote de software no ambiente do utilizador. É o mesmo que executar o comando `pixi global uninstall`

```sh
x pixi use rm jq
```

## Utilização

```sh
x pixi use [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pixi use add](#x-pixi-use-add) | Instalar o pacote no ambiente do utilizador. Equivalente a `pixi global install`. |
| [x pixi use ls](#x-pixi-use-ls) | Lista todos os pacotes Pixi instalados no ambiente do utilizador. Equivalente a `pixi global ls`. |
| [x pixi use rm](#x-pixi-use-rm) | Desinstalar o pacote de software no ambiente do utilizador. É o mesmo que executar o comando `pixi global uninstall` |


### x pixi use add

Instalar o pacote no ambiente do utilizador. Equivalente a `pixi global install`.


- **Utilização**:

```sh
x pixi use add <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |


### x pixi use ls

Lista todos os pacotes Pixi instalados no ambiente do utilizador. Equivalente a `pixi global ls`.


- **Utilização**:

```sh
x pixi use ls
```

### x pixi use rm

Desinstalar o pacote de software no ambiente do utilizador. É o mesmo que executar o comando `pixi global uninstall`


- **Utilização**:

```sh
x pixi use rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |
