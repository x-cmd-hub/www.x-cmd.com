---
url: /pt-pt/mod/keyring/get.md
---
# x keyring get

Recuperar do porta-chaves uma palavra-passe já armazenada

## Exemplos

o namespace predefinido é x-cmd-&lt;UID&gt;; usa --ns para ler a entrada de outro namespace

```sh
x keyring get --ns alice github
```

## Utilização

```sh
x keyring get [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (predefinição x-cmd-&lt;UID&gt;) |
