---
url: /de/mod/docker/refit.md
---
# x docker refit

Das angegebene Docker-Image neu bauen

## Beispiele

Auf Basis des Alpine-Images ein lokales Image namens 'alpine-with-jq' erstellen, das beim Build den Befehl `apk add jq` ausführt.

```sh
x docker refit --from alpine --to alpine-with-jq -- apk add jq
```

Auf Basis des Alpine-Images ein lokales Image namens 'alpine-with-jq' erstellen, das beim Build das Skript `prepare.sh` ausführt.

```sh
x docker refit --from alpine --to alpine-with-jq prepare.sh
```

Auf Basis des Ubuntu-Images ein lokales Image namens 'ubuntu-with-nodejs' erstellen, das beim Build den Befehl `apt install -y nodejs` ausführt.

```sh
x docker refit --from ubuntu --to ubuntu-with-nodejs -- apt install -y nodejs
```

## Verwendung

```sh
x docker refit
```