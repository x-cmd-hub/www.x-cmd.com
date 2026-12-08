---
url: /pl/mod/keyring/ls.md
---
# x keyring ls

Wypisz wpisy (domyślnie tylko własny UID); wynik to service&lt;TAB&gt;namespace


::: tip
Backend decyduje o wyliczaniu: keychain parsuje `security dump-keychain` (prawdziwa lista genp); KWallet używa `kwalletcli5 -l`; SecretService nie ma listy globalnej — tylko `secret-tool search service <svc>`. W Linuxie `-a` (wszystkie przestrzenie nazw) często zwraca pustkę; tak jest celowo.
:::


## Przykłady

Wypisz wpisy bieżącego UID

```sh
x keyring ls
```

Filtruj według service

```sh
x keyring ls github
```

Pokaż wpisy z określonej przestrzeni nazw

```sh
x keyring ls --ns alice
```

wypisz wszystkie przestrzenie nazw (obejście izolacji wg UID)

```sh
x keyring ls -a
```

## Użycie

```sh
x keyring ls [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | opcjonalny filtr po service |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--ns`, `--namespace` | nazwa przestrzeni nazw (domyślnie x-cmd-&lt;UID&gt;) |
| `-a`, `--all` | wypisz wszystkie przestrzenie nazw (obejście izolacji wg UID) |
