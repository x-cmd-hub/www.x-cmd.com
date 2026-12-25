---
url: /pt-pt/mod/mac/alias.md
---
# x mac alias

Definir um alias para o comando `x mac`

## Exemplos

Ativar a funcionalidade de alias, defini-lo como mcli e usar mcli em vez de x mac no futuro

```sh
x mac alias enable mcli
```

Ativar a funcionalidade de alias; se não for fornecido nenhum parâmetro, a predefinição é m, e podes usar m em vez de x mac no futuro

```sh
x mac alias enable
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac alias status](#x-mac-alias-status) | Verificar o estado atual do alias do comando `x mac` |
| [x mac alias enable](#x-mac-alias-enable) | Definir e ativar um alias para o comando `x mac` |
| [x mac alias disable](#x-mac-alias-disable) | Desativar o alias definido |


### x mac alias status

Verificar o estado atual do alias do comando `x mac`


- **Utilização**:

```sh
x mac alias status
```

### x mac alias enable

Definir e ativar um alias para o comando `x mac`


- **Utilização**:

```sh
x mac alias enable <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | alias |


### x mac alias disable

Desativar o alias definido


- **Utilização**:

```sh
x mac alias disable
```