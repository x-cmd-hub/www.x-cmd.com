---
url: /pt-br/mod/mac/alias.md
---
# x mac alias

Definir um alias para o comando `x mac`

## Exemplo

Ativar o recurso de alias, defini-lo como mcli e usar mcli no lugar de x mac no futuro

```sh
x mac alias enable mcli
```

Ativar o recurso de alias, se nenhum parâmetro for fornecido o padrão é m, e você pode usar m no lugar de x mac no futuro

```sh
x mac alias enable
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac alias status](#x-mac-alias-status) | Verificar o estado atual do alias do comando `x mac` |
| [x mac alias enable](#x-mac-alias-enable) | Definir e ativar um alias para o comando `x mac` |
| [x mac alias disable](#x-mac-alias-disable) | Desativar o alias definido |


### x mac alias status

Verificar o estado atual do alias do comando `x mac`


- **Uso**:

```sh
x mac alias status
```

### x mac alias enable

Definir e ativar um alias para o comando `x mac`


- **Uso**:

```sh
x mac alias enable <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | alias |


### x mac alias disable

Desativar o alias definido


- **Uso**:

```sh
x mac alias disable
```