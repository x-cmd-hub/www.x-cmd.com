---
url: /pt-br/mod/keyring/ls.md
---
# x keyring ls

Listar entradas (UID atual por padrão); a saída é service&lt;TAB&gt;namespace


::: tip
O backend determina a enumeração: o keychain analisa `security dump-keychain` (lista real de genp); o KWallet usa `kwalletcli5 -l`; o SecretService não tem lista global — apenas `secret-tool search service <svc>`. No Linux, `-a` (listar todos os namespaces) costuma retornar vazio; isso é intencional.
:::


## Exemplo

Listar as entradas do UID atual

```sh
x keyring ls
```

Filtrar por service

```sh
x keyring ls github
```

Mostrar as entradas de um namespace específico

```sh
x keyring ls --ns alice
```

listar todos os namespaces (contornar o isolamento por UID)

```sh
x keyring ls -a
```

## Uso

```sh
x keyring ls [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | filtro de service opcional |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (padrão x-cmd-&lt;UID&gt;) |
| `-a`, `--all` | listar todos os namespaces (contornar o isolamento por UID) |
