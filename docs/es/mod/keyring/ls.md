---
url: /es/mod/keyring/ls.md
---
# x keyring ls

Listar entradas (UID actual por defecto); la salida es service&lt;TAB&gt;namespace


::: tip
El backend determina la enumeración: keychain analiza `security dump-keychain` (lista real de genp); KWallet usa `kwalletcli5 -l`; SecretService no tiene lista global, solo `secret-tool search service <svc>`. En Linux, `-a` (listar todos los namespaces) suele devolver vacío; es intencionado.
:::


## Ejemplos

Listar las entradas de la UID actual

```sh
x keyring ls
```

Filtrar por service

```sh
x keyring ls github
```

Mostrar las entradas de un namespace concreto

```sh
x keyring ls --ns alice
```

listar todos los namespaces (evitar el aislamiento por UID)

```sh
x keyring ls -a
```

## Uso

```sh
x keyring ls [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | filtro de service opcional |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--ns`, `--namespace` | nombre del namespace (por defecto x-cmd-&lt;UID&gt;) |
| `-a`, `--all` | listar todos los namespaces (evitar el aislamiento por UID) |
