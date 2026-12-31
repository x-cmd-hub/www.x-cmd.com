---
url: /pt-br/mod/pixi/use.md
---
# x pixi use

Gerenciamento de pacotes de software no ambiente do usuário. Por padrão, equivale a executar `x pixi use add <pkg> [pkg...]` ou `pixi global install <pkg> [pkg...]`.

## Exemplo

Instalar o jq no ambiente do usuário. Equivalente a `pixi global install jq`

```sh
x pixi use jq
```

Instalar o shell fish e o jq no ambiente do usuário. Equivalente a `pixi global install fish jq`

```sh
x pixi use fish jq
```

Desinstalar o pacote de software no ambiente do usuário. É o mesmo que executar o comando `pixi global uninstall`

```sh
x pixi use rm jq
```

## Uso

```sh
x pixi use [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pixi use add](#x-pixi-use-add) | Instalar o pacote no ambiente do usuário. Equivalente a `pixi global install`. |
| [x pixi use ls](#x-pixi-use-ls) | Lista todos os pacotes Pixi instalados no ambiente do usuário. Equivalente a `pixi global ls`. |
| [x pixi use rm](#x-pixi-use-rm) | Desinstalar o pacote de software no ambiente do usuário. É o mesmo que executar o comando `pixi global uninstall` |


### x pixi use add

Instalar o pacote no ambiente do usuário. Equivalente a `pixi global install`.


- **Uso**:

```sh
x pixi use add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |


### x pixi use ls

Lista todos os pacotes Pixi instalados no ambiente do usuário. Equivalente a `pixi global ls`.


- **Uso**:

```sh
x pixi use ls
```

### x pixi use rm

Desinstalar o pacote de software no ambiente do usuário. É o mesmo que executar o comando `pixi global uninstall`


- **Uso**:

```sh
x pixi use rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do pacote |
