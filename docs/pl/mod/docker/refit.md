---
url: /pl/mod/docker/refit.md
---
# x docker refit

Przebuduj wskazany obraz Dockera

## Przykłady

Na podstawie obrazu Alpine utwórz lokalny obraz o nazwie 'alpine-with-jq', który podczas budowania wykonuje polecenie `apk add jq`.

```sh
x docker refit --from alpine --to alpine-with-jq -- apk add jq
```

Na podstawie obrazu Alpine utwórz lokalny obraz o nazwie 'alpine-with-jq', który podczas budowania wykonuje skrypt `prepare.sh`.

```sh
x docker refit --from alpine --to alpine-with-jq prepare.sh
```

Na podstawie obrazu Ubuntu utwórz lokalny obraz o nazwie 'ubuntu-with-nodejs', który podczas budowania wykonuje polecenie `apt install -y nodejs`.

```sh
x docker refit --from ubuntu --to ubuntu-with-nodejs -- apt install -y nodejs
```

## Użycie

```sh
x docker refit
```