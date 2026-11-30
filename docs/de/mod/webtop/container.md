---
url: /de/mod/webtop/container.md
---
# x webtop container

Webtop-Container verwalten

## Beispiele

Aus einem webtop-Image einen ubuntu-kde-Desktop-Systemcontainer erstellen

```sh
x webtop container run ubuntu-kde
```

Alle webtop-Container auflisten

```sh
x webtop container ps
```

In den Container x-webtop-40000 einloggen und eine Bash-Sitzung öffnen

```sh
x webtop container bash x-webtop-40000
```

Den Container x-webtop-40000 stoppen

```sh
x webtop container stop x-webtop-40000
```

Alle webtop-Container gewaltsam entfernen

```sh
x webtop container rmfa
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x webtop container rmfa](#x-webtop-container-rmfa) | Alle webtop-Container gewaltsam entfernen |
| [x webtop container run](#x-webtop-container-run) | Einen neuen Container aus einem webtop-Image erstellen und ausführen |
| [x webtop container ps](#x-webtop-container-ps) | Alle webtop-Container auflisten |
| [x webtop container stop](#x-webtop-container-stop) | Den webtop-Container stoppen |
| [x webtop container restart](#x-webtop-container-restart) | Den Webtop-Container neu starten. |
| [x webtop container start](#x-webtop-container-start) | Den gestoppten Webtop-Container starten. |
| [x webtop container rm](#x-webtop-container-rm) | Den webtop-Container entfernen |
| [x webtop container pause](#x-webtop-container-pause) | Alle Prozesse im webtop-Container anhalten |
| [x webtop container unpause](#x-webtop-container-unpause) | Die Prozesse im webtop-Container fortsetzen |
| [x webtop container bash](#x-webtop-container-bash) | In den webtop-Container einloggen und eine Bash-Sitzung öffnen |
| [x webtop container all](#x-webtop-container-all) | Alle webtop-Container mit einem Klick verwalten |


### x webtop container rmfa

Alle webtop-Container gewaltsam entfernen


- **Verwendung**:

```sh
x webtop container|c rmfa
```

### x webtop container run

Einen neuen Container aus einem webtop-Image erstellen und ausführen


- **Beispiele**:

Einen ubuntu-kde-Desktop-System-Container aus einem webtop-Image erstellen

```sh
x webtop container run ubuntu-kde
```

Einen ubuntu-kde-Container erstellen und 007 als Suffix des Containers festlegen

```sh
x webtop container run --name 007 ubuntu-kde
```

Einen ubuntu-kde-Container erstellen und die Verwendung von Port 40001 festlegen

```sh
x webtop container run -p 40001 ubuntu-kde
```

- **Verwendung**:

```sh
x webtop container|c run <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | webtop-Image |


### x webtop container ps

Alle webtop-Container auflisten


- **Verwendung**:

```sh
x webtop container|c ps [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--csv` | Ausgabe im CSV-Format |


### x webtop container stop

Den webtop-Container stoppen


- **Beispiele**:

Den Container mit dem Namen x-webtop-40000 stoppen

```sh
x webtop container stop x-webtop-40000
```

Den Container mit dem Suffixnamen 40000 stoppen

```sh
x webtop container stop 40000
```

Den Container mit der ID 1c574bbf68f1 stoppen

```sh
x webtop container stop --id 1c574bbf68f1
```

Alle webtop-Container stoppen

```sh
x webtop container stop --all
```

- **Verwendung**:

```sh
x webtop container|c stop [SUB_COMMAND] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Container |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x webtop container stop --all](#x-webtop-container-stop-all) | Alle webtop-Container stoppen |


### x webtop container stop --all

Alle webtop-Container stoppen


- **Verwendung**:

```sh
x webtop container|c stop --all|-a
```

### x webtop container restart

Den Webtop-Container neu starten.


- **Beispiele**:

Den Container mit dem Namen x-webtop-40000 neu starten

```sh
x webtop container restart x-webtop-40000
```

Den Container mit dem Suffixnamen 40000 neu starten

```sh
x webtop container restart 40000
```

Den Container mit der ID 1c574bbf68f1 neu starten

```sh
x webtop container restart --id 1c574bbf68f1
```

- **Verwendung**:

```sh
x webtop container|c restart <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Container |


### x webtop container start

Den gestoppten Webtop-Container starten.


- **Beispiele**:

Den Container mit dem Namen x-webtop-40000 starten

```sh
x webtop container start x-webtop-40000
```

Den Container mit dem Suffixnamen 40000 starten

```sh
x webtop container start 40000
```

Den Container mit der ID 1c574bbf68f1 starten

```sh
x webtop container start --id 1c574bbf68f1
```

- **Verwendung**:

```sh
x webtop container|c start <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Container |


### x webtop container rm

Den webtop-Container entfernen


- **Beispiele**:

Den Container mit dem Namen x-webtop-40000 entfernen

```sh
x webtop container rm x-webtop-40000
```

Den Container mit dem Suffixnamen 40000 entfernen

```sh
x webtop container rm 40000
```

Den Container mit der ID 1c574bbf68f1 entfernen

```sh
x webtop container rm --id 1c574bbf68f1
```

- **Verwendung**:

```sh
x webtop container|c rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Container |


### x webtop container pause

Alle Prozesse im webtop-Container anhalten


- **Beispiele**:

Alle Prozesse im Container x-webtop-40000 anhalten

```sh
x webtop container pause x-webtop-40000
```

Die Prozesse im Container mit der ID 1c574bbf68f1 anhalten

```sh
x webtop container pause --id 1c574bbf68f1
```

Alle Prozesse in den webtop-Containern anhalten

```sh
x webtop container pause --all
```

- **Verwendung**:

```sh
x webtop container|c pause [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Container |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x webtop container pause --all](#x-webtop-container-pause-all) | alle webtop-Container |


### x webtop container pause --all

alle webtop-Container


- **Verwendung**:

```sh
x webtop container|c pause --all|-a
```

### x webtop container unpause

Die Prozesse im webtop-Container fortsetzen


- **Beispiele**:

Alle Prozesse im Container x-webtop-40000 fortsetzen

```sh
x webtop container unpause x-webtop-40000
```

Die Prozesse im Container mit der ID 1c574bbf68f1 fortsetzen

```sh
x webtop container unpause --id 1c574bbf68f1
```

Alle Prozesse in den webtop-Containern fortsetzen

```sh
x webtop container unpause --all
```

- **Verwendung**:

```sh
x webtop container|c unpause [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Container |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x webtop container unpause --all](#x-webtop-container-unpause-all) | alle webtop-Container |


### x webtop container unpause --all

alle webtop-Container


- **Verwendung**:

```sh
x webtop container|c unpause --all|-a
```

### x webtop container bash

In den webtop-Container einloggen und eine Bash-Sitzung öffnen


- **Beispiele**:

In den Container x-webtop-40000 einloggen und eine Bash-Sitzung öffnen

```sh
x webtop container bash x-webtop-40000
```

- **Verwendung**:

```sh
x webtop container|c bash <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Container |


### x webtop container all

Alle webtop-Container mit einem Klick verwalten


- **Beispiele**:

Alle webtop-Container anhalten

```sh
x webtop container all stop
```

Alle webtop-Container neu starten

```sh
x webtop container all restart
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x webtop container all pause](#x-webtop-container-all-pause) | Alle Prozesse in den webtop-Containern anhalten |
| [x webtop container all unpause](#x-webtop-container-all-unpause) | Alle Prozesse in jedem webtop-Container fortsetzen |
| [x webtop container all start](#x-webtop-container-all-start) | Alle webtop-Container starten |
| [x webtop container all restart](#x-webtop-container-all-restart) | Alle webtop-Container neu starten |
| [x webtop container all stop](#x-webtop-container-all-stop) | Alle webtop-Container anhalten |


### x webtop container all pause

Alle Prozesse in den webtop-Containern anhalten


- **Verwendung**:

```sh
x webtop container|c all pause
```

### x webtop container all unpause

Alle Prozesse in jedem webtop-Container fortsetzen


- **Verwendung**:

```sh
x webtop container|c all unpause
```

### x webtop container all start

Alle webtop-Container starten


- **Verwendung**:

```sh
x webtop container|c all start
```

### x webtop container all restart

Alle webtop-Container neu starten


- **Verwendung**:

```sh
x webtop container|c all restart
```

### x webtop container all stop

Alle webtop-Container anhalten


- **Verwendung**:

```sh
x webtop container|c all stop
```