---
url: /pt-pt/mod/keyring/cls.md
---
# x keyring cls

Listagem do iCloud Keychain (apenas macOS)


::: tip
Analisa a saída de `security dump-keychain` (a lista de pesquisa predefinida inclui o iCloud) e filtra como o `ls`. Namespace atual por predefinição; `-a` lista todos.
:::


## Utilização

```sh
x keyring cls [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | filtro de service opcional |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (predefinição x-cmd-keyring, partilhado entre dispositivos Apple) |
| `-a`, `--all` | listar todos os namespaces |
