---
url: /pt-br/mod/keyring/get.md
---
# x keyring get

Recuperar do chaveiro uma senha já armazenada

## Exemplo

o namespace padrão é x-cmd-&lt;UID&gt;; use --ns para ler a entrada de outro namespace

```sh
x keyring get --ns alice github
```

## Uso

```sh
x keyring get [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (padrão x-cmd-&lt;UID&gt;) |
