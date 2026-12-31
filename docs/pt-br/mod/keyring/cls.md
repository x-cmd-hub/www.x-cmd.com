---
url: /pt-br/mod/keyring/cls.md
---
# x keyring cls

Listagem do iCloud Keychain (somente macOS)


::: tip
Analisa a saída de `security dump-keychain` (a lista de busca padrão inclui iCloud) e filtra como o `ls`. Namespace atual por padrão; `-a` lista todos.
:::


## Uso

```sh
x keyring cls [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | filtro de service opcional |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (padrão x-cmd-keyring, compartilhado entre dispositivos Apple) |
| `-a`, `--all` | listar todos os namespaces |
