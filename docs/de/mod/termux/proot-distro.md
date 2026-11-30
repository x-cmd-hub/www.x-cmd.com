---
url: /de/mod/termux/proot-distro.md
---
# x termux proot-distro

Ein PRoot-basierter Linux-Distributionsmanager für Termux, der die einfache Installation und den Start von Distributionen wie Ubuntu und Debian ermöglicht.

## Beispiele

Unterstützte Distributionen auflisten

```sh
x termux pd ls
```

Die Ubuntu-Distribution installieren

```sh
x termux pd install ubuntu
```

Die Ubuntu-Distribution starten

```sh
x termux pd run ubuntu
```

Bei der Ubuntu-Distribution anmelden

```sh
x termux pd login ubuntu
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x termux proot-distro cnpatch](#x-termux-proot-distro-cnpatch) | Wir werden eine neue Codebasis für proot-distro erstellen, die eine modifizierte Version des ursprünglichen termux-proot-distro ist.

Wir verwenden aria2 anstelle von curl, um fortsetzbare Downloads zu gewährleisten (mit einer Parallelitätsgrenze von 2). Für Benutzer in Festlandchina werden einige GitHub-Adressen automatisch in Codeberg-Adressen umgewandelt.

Daher müssen Benutzer die Spiegelsource nicht manuell über den Befehl mirror einstellen.

Da proot-distro die Hashsumme des Images überprüft, um die Sicherheit zu gewährleisten, wird der Download entsprechend umgeleitet.

Dieser Befehl befindet sich noch in der experimentellen Phase. |
| [x termux proot-distro install](#x-termux-proot-distro-install) | Installieren Sie eine angegebene Distribution. |
| [x termux proot-distro run](#x-termux-proot-distro-run) | Führen Sie einen Befehl in der angegebenen Distribution aus. Ähnlich wie `x termux pg login`, lädt und installiert die Distribution jedoch automatisch.

Später werden weitere Funktionen im Stil von docker run hinzugefügt.

Ähnlich wie bei login dauert es eine gewisse Zeit, einen proot-Container zu erstellen, und wenn das Android-Gerät eine Stromoptimierung für die Termux App vornimmt, kann dies zu Schwankungen bei der Erstellungszeit führen (auf meinem Gerät schwanken die Werte zwischen 2 s und 10 s, stabilisieren sich aber bei 2 s, wenn die Stromoptimierung deaktiviert ist). |
| [x termux proot-distro prep](#x-termux-proot-distro-prep) | Bereiten Sie die Laufzeitumgebung für proot-distro vor, dieser Befehl wird normalerweise nicht manuell aufgerufen.

Die Implementierung erfolgt durch Installation von proot und proot-distro über pkg, der Unterbefehl run ruft sie intern bei Bedarf automatisch auf. |
| [x termux proot-distro help](#x-termux-proot-distro-help) | Diese Hilfeinformation anzeigen. |
| [x termux proot-distro backup](#x-termux-proot-distro-backup) | Sichern Sie eine angegebene Distribution. |
| [x termux proot-distro list](#x-termux-proot-distro-list) | Unterstützte Distributionen und ihren Installationsstatus auflisten. |
| [x termux proot-distro login](#x-termux-proot-distro-login) | Starten Sie eine Login-Shell für die angegebene Distribution. |
| [x termux proot-distro remove](#x-termux-proot-distro-remove) | Löschen Sie eine angegebene Distribution. WARNUNG: Dieser Befehl zerstört Daten! |
| [x termux proot-distro rename](#x-termux-proot-distro-rename) | Benennen Sie eine installierte Distribution um. |
| [x termux proot-distro reset](#x-termux-proot-distro-reset) | Installieren Sie eine angegebene Distribution von Grund auf neu. WARNUNG: Dieser Befehl zerstört Daten! |
| [x termux proot-distro restore](#x-termux-proot-distro-restore) | Stellen Sie eine angegebene Distribution wieder her. WARNUNG: Dieser Befehl zerstört Daten! |
| [x termux proot-distro clear-cache](#x-termux-proot-distro-clear-cache) | Leeren Sie den Cache der heruntergeladenen Dateien. |
| [x termux proot-distro copy](#x-termux-proot-distro-copy) | Kopieren Sie Dateien aus der Distribution oder in sie. |
| [x termux proot-distro rootfs](#x-termux-proot-distro-rootfs) | Gibt das Verzeichnis aus, das das Stammverzeichnis der Distribution speichert. |
| [x termux proot-distro cd](#x-termux-proot-distro-cd) | Wechseln Sie in das Stammverzeichnis der angegebenen Distribution. |


### x termux proot-distro cnpatch

Wir werden eine neue Codebasis für proot-distro erstellen, die eine modifizierte Version des ursprünglichen termux-proot-distro ist.

Wir verwenden aria2 anstelle von curl, um fortsetzbare Downloads zu gewährleisten (mit einer Parallelitätsgrenze von 2). Für Benutzer in Festlandchina werden einige GitHub-Adressen automatisch in Codeberg-Adressen umgewandelt.

Daher müssen Benutzer die Spiegelsource nicht manuell über den Befehl mirror einstellen.

Da proot-distro die Hashsumme des Images überprüft, um die Sicherheit zu gewährleisten, wird der Download entsprechend umgeleitet.

Dieser Befehl befindet sich noch in der experimentellen Phase.


- **Verwendung**:

```sh
x termux proot-distro|pd cnpatch
```

### x termux proot-distro install

Installieren Sie eine angegebene Distribution.


- **Verwendung**:

```sh
x termux proot-distro|pd install|i
```

### x termux proot-distro run

Führen Sie einen Befehl in der angegebenen Distribution aus. Ähnlich wie `x termux pg login`, lädt und installiert die Distribution jedoch automatisch.

Später werden weitere Funktionen im Stil von docker run hinzugefügt.

Ähnlich wie bei login dauert es eine gewisse Zeit, einen proot-Container zu erstellen, und wenn das Android-Gerät eine Stromoptimierung für die Termux App vornimmt, kann dies zu Schwankungen bei der Erstellungszeit führen (auf meinem Gerät schwanken die Werte zwischen 2 s und 10 s, stabilisieren sich aber bei 2 s, wenn die Stromoptimierung deaktiviert ist).


- **Beispiele**:

ls /bin in der Debian-Distribution ausführen

```sh
x termux pd run debian ls /bin
```

sh in der Alpine-Distribution ausführen

```sh
x termux pd run alpine sh
```

- **Verwendung**:

```sh
x termux proot-distro|pd run
```

### x termux proot-distro prep

Bereiten Sie die Laufzeitumgebung für proot-distro vor, dieser Befehl wird normalerweise nicht manuell aufgerufen.

Die Implementierung erfolgt durch Installation von proot und proot-distro über pkg, der Unterbefehl run ruft sie intern bei Bedarf automatisch auf.


- **Verwendung**:

```sh
x termux proot-distro|pd prep
```

### x termux proot-distro help

Diese Hilfeinformation anzeigen.


- **Verwendung**:

```sh
x termux proot-distro|pd help
```

### x termux proot-distro backup

Sichern Sie eine angegebene Distribution.


- **Verwendung**:

```sh
x termux proot-distro|pd backup
```

### x termux proot-distro list

Unterstützte Distributionen und ihren Installationsstatus auflisten.


- **Verwendung**:

```sh
x termux proot-distro|pd list|ls
```

### x termux proot-distro login

Starten Sie eine Login-Shell für die angegebene Distribution.


- **Verwendung**:

```sh
x termux proot-distro|pd login|l
```

### x termux proot-distro remove

Löschen Sie eine angegebene Distribution. WARNUNG: Dieser Befehl zerstört Daten!


- **Verwendung**:

```sh
x termux proot-distro|pd remove|rm
```

### x termux proot-distro rename

Benennen Sie eine installierte Distribution um.


- **Verwendung**:

```sh
x termux proot-distro|pd rename
```

### x termux proot-distro reset

Installieren Sie eine angegebene Distribution von Grund auf neu. WARNUNG: Dieser Befehl zerstört Daten!


- **Verwendung**:

```sh
x termux proot-distro|pd reset
```

### x termux proot-distro restore

Stellen Sie eine angegebene Distribution wieder her. WARNUNG: Dieser Befehl zerstört Daten!


- **Verwendung**:

```sh
x termux proot-distro|pd restore
```

### x termux proot-distro clear-cache

Leeren Sie den Cache der heruntergeladenen Dateien.


- **Verwendung**:

```sh
x termux proot-distro|pd clear-cache|clear
```

### x termux proot-distro copy

Kopieren Sie Dateien aus der Distribution oder in sie.


- **Verwendung**:

```sh
x termux proot-distro|pd copy|cp
```

### x termux proot-distro rootfs

Gibt das Verzeichnis aus, das das Stammverzeichnis der Distribution speichert.


- **Verwendung**:

```sh
x termux proot-distro|pd rootfs
```

### x termux proot-distro cd

Wechseln Sie in das Stammverzeichnis der angegebenen Distribution.


- **Verwendung**:

```sh
x termux proot-distro|pd cd
```