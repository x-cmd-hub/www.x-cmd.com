---
url: /pt-br/mod/ssh.md
---
# x ssh

Fornece conexões SSH aprimoradas com implantação da ferramenta x-cmd em hosts remotos.

## Exemplo

Exemplo: implantar a ferramenta x-cmd no host remoto

```sh
x ssh setup user@hostname
```

## Uso

```sh
x ssh [SUB_COMMAND] <#1> <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Host |
| `#n` | estende o subcomando ou as opções de `ssh` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ssh setup](/pt-br/mod/ssh/setup.md) | Implantar a ferramenta x-cmd no host remoto |
