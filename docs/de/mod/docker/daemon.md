---
url: /de/mod/docker/daemon.md
---
# x docker daemon

Verwaltet den Docker-Daemon und ermöglicht die Konfiguration von Proxies, Registry-Quellen und Neustarts.


::: info
Dieser Befehl ändert die Datei /etc/docker/daemon.json, um den Docker-Daemon zu konfigurieren, und verwendet daher das sudo-Modul für die Ausführung.
:::


## Beispiele

Den Docker-Mirror auf "https://docker.m.daocloud.io" setzen

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Den konfigurierten Mirror anzeigen

```sh
x docker daemon mirror info
```

Den Daemon-Proxy auf 127.0.0.1:7070 setzen

```sh
x docker daemon proxy set 127.0.0.1:7070
```

Daemon-Proxy zurücksetzen

```sh
x docker daemon proxy unset
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker daemon mirror](#x-docker-daemon-mirror) | Dieses Modul ändert die Registrierungsquelle, indem es die Datei `/etc/docker/daemon.json` bearbeitet; für die Änderungen ist ein Neustart erforderlich. |
| [x docker daemon proxy](#x-docker-daemon-proxy) | Proxy-Konfiguration des Docker-Daemons verwalten |
| [x docker daemon restart](#x-docker-daemon-restart) | Der Neustart des Docker-Daemons ist ein-riskantes Unterfangen; alle laufenden oder pausierten Container werden heruntergefahren. |


### x docker daemon mirror

Dieses Modul ändert die Registrierungsquelle, indem es die Datei `/etc/docker/daemon.json` bearbeitet; für die Änderungen ist ein Neustart erforderlich.


- **Beispiele**:

Docker-Spiegel auf "https://docker.m.daocloud.io" setzen

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Spiegel zurücksetzen

```sh
x docker daemon mirror unset
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker daemon mirror set](#x-docker-daemon-mirror-set) | Spiegel setzen |
| [x docker daemon mirror unset](#x-docker-daemon-mirror-unset) | Spiegel zurücksetzen |
| [x docker daemon mirror info](#x-docker-daemon-mirror-info) | Den konfigurierten Spiegel anzeigen |


### x docker daemon mirror set

Spiegel setzen


- **Beispiele**:

Docker-Spiegel auf "https://docker.m.daocloud.io" setzen

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

- **Verwendung**:

```sh
x docker daemon|d mirror set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Spiegelpfad |


### x docker daemon mirror unset

Spiegel zurücksetzen


- **Verwendung**:

```sh
x docker daemon|d mirror unset
```

### x docker daemon mirror info

Den konfigurierten Spiegel anzeigen


- **Verwendung**:

```sh
x docker daemon|d mirror info
```

### x docker daemon proxy

Proxy-Konfiguration des Docker-Daemons verwalten


- **Beispiele**:

Daemon-Proxy auf 127.0.0.1:7070 setzen

```sh
x docker daemon proxy set 127.0.0.1:7070
```

Daemon-Proxy zurücksetzen

```sh
x docker daemon proxy unset
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker daemon proxy set](#x-docker-daemon-proxy-set) | Daemon-Proxy setzen |
| [x docker daemon proxy unset](#x-docker-daemon-proxy-unset) | Daemon-Proxy zurücksetzen |
| [x docker daemon proxy info](#x-docker-daemon-proxy-info) | Proxy-Konfiguration des Daemons anzeigen |


### x docker daemon proxy set

Daemon-Proxy setzen


- **Beispiele**:

Daemon-Proxy auf 127.0.0.1:7070 setzen

```sh
x docker daemon proxy set 127.0.0.1:7070
```

- **Verwendung**:

```sh
x docker daemon|d proxy set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Proxy-Pfad |


### x docker daemon proxy unset

Daemon-Proxy zurücksetzen


- **Verwendung**:

```sh
x docker daemon|d proxy unset
```

### x docker daemon proxy info

Proxy-Konfiguration des Daemons anzeigen


- **Verwendung**:

```sh
x docker daemon|d proxy info
```

### x docker daemon restart

Der Neustart des Docker-Daemons ist ein-riskantes Unterfangen; alle laufenden oder pausierten Container werden heruntergefahren.


- **Verwendung**:

```sh
x docker daemon|d restart
```