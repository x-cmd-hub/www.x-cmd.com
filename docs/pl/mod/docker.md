---
url: /pl/mod/docker.md
---
# x docker

Warstwa nad natywnymi poleceniami Dockera oparta na x-cmd, oferująca interaktywne interfejsy i skrócone polecenia, aby uprościć zarządzanie kontenerami i obrazami oraz poprawić przepływy pracy deweloperów i DevOps.


::: tip
Środowisko interaktywne ma domyślnie ustawiony alias `alias xd='x docker'`
:::


## Przykłady

Pobierz obraz ubuntu z ECR

```sh
x docker ecpull ubuntu
```

Uruchom nowy kontener i zainstaluj x-cmd, ale plik rc nie zostanie zmieniony; x-cmd nie jest uruchamiany domyślnie, musisz ręcznie wykonać `x-cmd`

```sh
x docker run -x [OPTIONS] <IMAGE>
```

Zainstaluj x-cmd w działającym kontenerze i wykonaj polecenie; zostanie podjęta próba zmiany pliku rc

```sh
x docker exec -x [OPTIONS] <CONTAINER> <COMMAND>
```

Interaktywny interfejs zarządzania Dockerem oparty na fzf, umożliwiający szybki dostęp do kontenerów i obrazów

```sh
xd fz
```

Pobierz obraz alpine z ECR

```sh
x docker ecpull alpine
```

Uruchom typeinc, aby sprawdzić szybkość i dokładność pisania

```sh
xd alp typeinc
```

Wyszukaj informacje o ASN i routingu dla bing.com

```sh
xd alp asn -n bing.com
```

Przekieruj wyjście ASCII jako strumień YAML do yq działającego w kontenerze

```sh
x ascii --yml | xd alp yq
```

## Użycie

```sh
x docker [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Rozszerza podpolecenie lub opcje `docker` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker lz](/pl/mod/docker/lz.md) | Zarządzanie kontenerami, obrazami, sieciami i innymi zasobami Dockera przez TUI lazydocker |
| [x docker fz](/pl/mod/docker/fz.md) | Interaktywny interfejs zarządzania Dockerem oparty na fzf, umożliwiający szybki dostęp do kontenerów i obrazów |
| [x docker alpine](/pl/mod/docker/alpine.md) | Piaskownica aplikacji oparta na Alpine |
| [x docker ubuntu](/pl/mod/docker/ubuntu.md) | Piaskownica aplikacji oparta na Ubuntu |
| [x docker kali](/pl/mod/docker/kali.md) | Piaskownica aplikacji oparta na Kali |
| [x docker debian](/pl/mod/docker/debian.md) | Piaskownica aplikacji oparta na Debian |
| [x docker fedora](/pl/mod/docker/fedora.md) | Piaskownica aplikacji oparta na Fedora |
| [x docker daemon](/pl/mod/docker/daemon.md) | Zarządza demonem Docker, umożliwiając konfigurację serwerów proxy, źródeł rejestru i restartów. |
| [x docker mirror](/pl/mod/docker/mirror.md) | Skonfiguruj domyślne lustro i pobieraj obrazy z tego źródła lub ze wskazanego źródła |
| [x docker setup](/pl/mod/docker/setup.md) | Wstrzyknąć x-cmd do kontenera Dockera |
| [x docker refit](/pl/mod/docker/refit.md) | Przebuduj wskazany obraz Dockera |
| [x docker snap](/pl/mod/docker/snap.md) | Uruchom wskazany pakiet. Jeśli obraz nie jest dostępny lokalnie, zostanie automatycznie zbudowany |
| [x docker snapx](/pl/mod/docker/snapx.md) | Wejdź interaktywnie do wskazanego kontenera i wykonaj polecenie. |
| [x docker image](/pl/mod/docker/image.md) | Zarządzanie obrazami |
| [x docker images](/pl/mod/docker/images.md) | Wypisz obrazy |
| [x docker ecpull](/pl/mod/docker/ecpull.md) | Pobieranie bazowych obrazów Dockera z Amazon ECR |
| [x docker container](/pl/mod/docker/container.md) | Zarządzanie kontenerami |
| [x docker ps](/pl/mod/docker/ps.md) | Wypisz kontenery |
| [x docker run](/pl/mod/docker/run.md) | Utwórz i uruchom nowy kontener z obrazu |
| [x docker exec](/pl/mod/docker/exec.md) | Wykonaj polecenie w działającym kontenerze |
| [x docker network](/pl/mod/docker/network.md) | Zarządzanie sieciami |
| [x docker info](/pl/mod/docker/info.md) | Wyświetl informacje o całym systemie |
| [x docker init](/pl/mod/docker/init.md) | Zainicjuj konfigurację modułu Docker za pomocą interaktywnych monitów |
| [x docker cfg](/pl/mod/docker/cfg.md) | Zarządzaj plikami konfiguracji i preferencjami związanymi z modułem Docker |
| [x docker cur](/pl/mod/docker/cur.md) | Zarządzaj wartościami domyślnymi bieżącej sesji Docker |
