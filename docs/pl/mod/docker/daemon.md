---
url: /pl/mod/docker/daemon.md
---
# x docker daemon

Zarządza demonem Docker, umożliwiając konfigurację serwerów proxy, źródeł rejestru i restartów.


::: info
To polecenie modyfikuje plik /etc/docker/daemon.json w celu skonfigurowania demona Dockera, dlatego uruchamia się za pomocą modułu sudo.
:::


## Przykłady

Ustaw lustro Dockera na "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Wyświetl skonfigurowane lustro

```sh
x docker daemon mirror info
```

Ustaw proxy demona na 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

Wyłącz proxy demona

```sh
x docker daemon proxy unset
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker daemon mirror](#x-docker-daemon-mirror) | Ten moduł zmienia źródło rejestru, edytując plik `/etc/docker/daemon.json`; zmiany zaczną obowiązywać po restarcie. |
| [x docker daemon proxy](#x-docker-daemon-proxy) | Zarządzaj konfiguracją proxy demona docker |
| [x docker daemon restart](#x-docker-daemon-restart) | Zrestartowanie demona Dockera to operacja wysokiego ryzyka; wszystkie działające lub wstrzymane kontenery zostaną wyłączone. |


### x docker daemon mirror

Ten moduł zmienia źródło rejestru, edytując plik `/etc/docker/daemon.json`; zmiany zaczną obowiązywać po restarcie.


- **Przykłady**:

Ustaw lustro docker na "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Wyczyść lustro

```sh
x docker daemon mirror unset
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x docker daemon mirror set](#x-docker-daemon-mirror-set) | Ustaw lustro |
| [x docker daemon mirror unset](#x-docker-daemon-mirror-unset) | Wyczyść lustro |
| [x docker daemon mirror info](#x-docker-daemon-mirror-info) | Pokaż skonfigurowane lustro |


### x docker daemon mirror set

Ustaw lustro


- **Przykłady**:

Ustaw lustro docker na "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

- **Użycie**:

```sh
x docker daemon|d mirror set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka lustra |


### x docker daemon mirror unset

Wyczyść lustro


- **Użycie**:

```sh
x docker daemon|d mirror unset
```

### x docker daemon mirror info

Pokaż skonfigurowane lustro


- **Użycie**:

```sh
x docker daemon|d mirror info
```

### x docker daemon proxy

Zarządzaj konfiguracją proxy demona docker


- **Przykłady**:

Ustaw proxy demona na 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

Wyczyść proxy demona

```sh
x docker daemon proxy unset
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x docker daemon proxy set](#x-docker-daemon-proxy-set) | Ustaw proxy demona |
| [x docker daemon proxy unset](#x-docker-daemon-proxy-unset) | Wyczyść proxy demona |
| [x docker daemon proxy info](#x-docker-daemon-proxy-info) | Pokaż konfigurację proxy demona |


### x docker daemon proxy set

Ustaw proxy demona


- **Przykłady**:

Ustaw proxy demona na 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

- **Użycie**:

```sh
x docker daemon|d proxy set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka proxy |


### x docker daemon proxy unset

Wyczyść proxy demona


- **Użycie**:

```sh
x docker daemon|d proxy unset
```

### x docker daemon proxy info

Pokaż konfigurację proxy demona


- **Użycie**:

```sh
x docker daemon|d proxy info
```

### x docker daemon restart

Zrestartowanie demona Dockera to operacja wysokiego ryzyka; wszystkie działające lub wstrzymane kontenery zostaną wyłączone.


- **Użycie**:

```sh
x docker daemon|d restart
```