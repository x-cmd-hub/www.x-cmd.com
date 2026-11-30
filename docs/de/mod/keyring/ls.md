---
url: /de/mod/keyring/ls.md
---
# x keyring ls

Einträge auflisten (standardmäßig nur eigene UID); Ausgabe ist service&lt;TAB&gt;namespace


::: tip
Das Backend bestimmt die Aufzählung: keychain parst `security dump-keychain` (echte genp-Liste); KWallet nutzt `kwalletcli5 -l`; SecretService hat keine globale Liste — nur `secret-tool search service <svc>`. Unter Linux liefert `-a` (alle Namespaces) oft leer; das ist beabsichtigt.
:::


## Beispiele

Einträge der aktuellen UID auflisten

```sh
x keyring ls
```

Nach service filtern

```sh
x keyring ls github
```

Einträge eines bestimmten namespace anzeigen

```sh
x keyring ls --ns alice
```

alle Namespaces auflisten (UID-Isolation umgehen)

```sh
x keyring ls -a
```

## Verwendung

```sh
x keyring ls [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | optionaler service-Filter |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ns`, `--namespace` | namespace-Name (Standard x-cmd-&lt;UID&gt;) |
| `-a`, `--all` | alle Namespaces auflisten (UID-Isolation umgehen) |
