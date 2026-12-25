---
url: /pt-pt/mod/ssh.md
---
# x ssh

Fornece ligações SSH melhoradas com implementação da ferramenta x-cmd em hosts remotos.

## Exemplos

Exemplo: fazer deploy da ferramenta x-cmd no host remoto

```sh
x ssh setup user@hostname
```

## Utilização

```sh
x ssh [SUB_COMMAND] <#1> <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Host |
| `#n` | estende o subcomando ou as opções de `ssh` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ssh setup](/pt-pt/mod/ssh/setup.md) | Fazer deploy da ferramenta x-cmd no host remoto |
