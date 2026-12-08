---
url: /pl/mod/abox/start.md
---
# x abox start

Uruchom nowy kontener abox


::: tip Jeśli nie podano nazwy kontenera, domyślnie używany jest "abox-0".
Przy użyciu --pass lub --key wymagane jest podanie --port.
:::


## Przykłady

Uruchom kontener z kluczem publicznym SSH i mapowaniem portu

```sh
x abox start --key <ssh-pubkey-file> --port 2222
```

Usuń domyślny kontener

```sh
x abox rm
```

Uruchom domyślny kontener (bez SSH)

```sh
x abox start
```

Uruchom kontener z losowym hasłem i połącz się przez SSH (hasło znajdziesz w wyniku uruchomienia)

```sh
x abox start --pass - --port 2222 && ssh -p 2222 ai@localhost
```

Uruchom kontener o nazwie mybox z kluczem publicznym SSH i połącz się odpowiadającym kluczem prywatnym

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2223 -n mybox && ssh -p 2223 -i ~/.ssh/id_rsa ai@localhost
```

Uruchom kontener ze współdzieleniem Dockera hosta (polecenia docker działają bezpośrednio w kontenerze)

```sh
x abox start --dind
```

## Użycie

```sh
x abox start [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--key` |  | Ścieżka do pliku klucza publicznego SSH (wymaga --port) |
| `--pass` |  | Hasło SSH (wymaga --port, użyj "-", aby automatycznie wygenerować losowe hasło) |
| `--port`, `-p` |  | Mapowanie portu SSH (port hosta) |
| `--name`, `-n` |  | Nazwa kontenera |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--dind` | Zamontuj gniazdo Dockera hosta, aby Docker hosta był dostępny w kontenerze (jak x docker run --dind) |
