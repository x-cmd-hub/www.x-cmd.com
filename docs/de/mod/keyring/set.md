---
url: /de/mod/keyring/set.md
---
# x keyring set

Ein Passwort in den Keychain schreiben; namespace-Standard ist x-cmd-&lt;UID&gt;. Passwort über stdin leiten (oder über stille tty-Abfrage)


::: tip
Reihenfolge der Positionsargumente: service zuerst, optionales Passwort danach. Das namespace ist kein Positionsargument mehr — es läuft über `--ns`.
:::


## Beispiele

Stille tty-Abfrage nach dem Passwort

```sh
x keyring set github alice
```

In Skripten über stdin leiten (printf bevorzugen, nicht echo)

```sh
printf '%s' "$pw" | x keyring set github alice
```

Standard-namespace überschreiben, damit deploy-bot einen eigenen Bereich hat

```sh
x keyring set --ns deploy-bot github alice
```

## Verwendung

```sh
x keyring set [FLAGS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | service-Name |
| `#2` | password (weglassen, um von stdin / tty-Prompt zu lesen) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ns`, `--namespace` | namespace-Name (Standard x-cmd-&lt;UID&gt;) |
