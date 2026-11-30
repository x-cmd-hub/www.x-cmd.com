---
url: /de/start/installation.md
---

# Installationsanleitung

Dieser Leitfaden beschreibt, wie du x-cmd in verschiedenen Shell-Umgebungen und auf verschiedenen Betriebssystemen installierst, aktualisierst und deinstallierst.

x-cmd ist eine Kommandozeilen-Bibliothek bzw. Toolbox, entwickelt mit POSIX-Shell-kompatibler Syntax und mit dem Ziel, flexibel und leichtgewichtig zu arbeiten. Um die Belastung des Systems gering zu halten, hängt die x-cmd-Kernlaufzeit nur von bereits vorhandenen Systembefehlen ab und arbeitet ausschließlich im Benutzerverzeichnis, sodass Installation und die meisten Anwendungsfälle keine Root-Rechte erfordern.

Zwischen Systemen und Shells gibt es Unterschiede. Dank der Rückmeldungen und der Unterstützung durch die Nutzer stellt x-cmd für diese Varianten Lösungen bereit.

Nach der erfolgreichen Installation lies gern den [Einsteigerguide](/de/start/get-started.md). Er zeigt dir schnell die Kernfunktionen von x-cmd, darunter Autovervollständigung, Theme-Anpassung, Modulverwaltung und Paketverwaltung.

## Das POSIX-Shell-Installationsskript nutzen

Die bequemste Installationsmethode ist das offizielle x-cmd-Installationsskript, das unter [get.x-cmd.com](https://github.com/x-cmd/get/blob/main/index.html) bereitsteht.

Dieses Skript ist in POSIX-Shell-kompatibler Syntax geschrieben. Du kannst es mit `curl` oder `wget` herunterladen und direkt unter **bash, zsh, dash, ash** ausführen.

::::ul
:::li Installation mit dem `curl`-Befehl
```sh
eval "$(curl https://get.x-cmd.com)"
```
:::

:::li Installation mit dem `wget`-Befehl
```sh
eval "$(wget -O- https://get.x-cmd.com)"
```
:::
::::

<Terminal
   demo="/start/install-cmd-curl.en.json,/start/install-cmd-wget.en.json"
   btn="curl,wget"
   name="curl,wget"
   desc="curl command installation,wget command installation"
   size="large"
/>

## Installation unter Fish, Elvish, Nushell, Xonsh, Tcsh

Da das Installationsskript POSIX-Shell-Syntax verwendet, kann es in Nicht-POSIX-Shell-Umgebungen nicht direkt ausgeführt werden. Bitte verwende die folgenden Befehle:

::: code-group

```bash [curl]
curl https://get.x-cmd.com | sh
```

```bash [wget]
wget -O- https://get.x-cmd.com | sh
```

:::

Nach der Installation konfigurierst du mit dem Befehl `x <shell-name> --setup` das automatische Laden von x-cmd beim Start der Shell:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Dokumentation zu den Themen:
- [fish](/de/start/fish.md)
- [elvish](/de/start/elvish.md)
- [nushell](/de/start/nushell.md)
- [xonsh](/de/start/xonsh.md)
- [tcsh](/de/start/tcsh.md)

## Installation unter Windows und PowerShell

Wir bieten das Batch-Skript [x-cmd.bat](https://get.x-cmd.com/x-cmd.bat) zum Download an; ein Doppelklick startet die Installation.

Alternativ kannst du es aus PowerShell heraus aufrufen:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

- Ausführliche Dokumentation: [Windows-Installation](/de/start/windows.md), [PowerShell-Thema](/de/start/powershell.md)

## Installation über den Systempaketmanager

### Homebrew (macOS & Linux)

[![Homebrew Version](https://img.shields.io/homebrew/v/x-cmd?logo=homebrew&style=flat&colorA=18181B&colorB=107fbc&label=Homebrew)](https://formulae.brew.sh/formula/x-cmd)

x-cmd ist offizieller Bestandteil von [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core) — die Homebrew-Maintainer liefern vorgebaute Flaschen für macOS und Linux, ein lokaler Build ist nicht nötig.

::::ol
:::li Installationsbefehl ausführen
```sh
brew install x-cmd
```
:::
:::li Nach erfolgreicher Installation in der aktuellen Benutzerumgebung aktivieren <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::

### APT (Ubuntu/Debian)

x-cmd hat über [ITP #1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644) die Aufnahme in die offiziellen Debian-Repositories beantragt. Besonderer Dank an [Benj. Mako Hill](https://mako.cc/) (Debian-Entwickler) für die Zeit, die er für das Review und die Beratung investiert hat.

Der Antrag läuft noch; aktueller Stand:

1. Ein regelkonformes `.deb`-Paket bauen und so bereitstellen, dass die Reviewer darauf zugreifen können. Dieser Schritt ist erledigt; die Artefakte liegen auf [GitHub Releases](https://github.com/x-cmd/x-cmd/releases).

2. Ein offizielles APT-Repository mit GPG-Signaturen und `Release`-Metadaten aufsetzen. Das Gerüst [`x-cmd/deb`](https://github.com/x-cmd/deb) steht; die GPG-Signierung wird ergänzt.

Wenn du mit dem Debian-Paketierungsprozess vertraut bist, unterstütze gerne beim Review, beim Testen oder indem du einen Sponsor empfiehlst — antworte einfach auf [Bug 1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). **Danke an jeden Entwickler, der dazu beiträgt, dass x-cmd in den Mainstream-Distributionen ankommt.**

Details zur Nutzung und Paketierung des x-cmd-deb-Pakets findest du unter [x-cmd.com/deb](https://x-cmd.com/deb/).

#### Offizielles APT-Repository (empfohlen)

x-cmd liefert ein offizielles APT-Repository unter [`https://www.x-cmd.com/deb/`](https://github.com/x-cmd/deb). Das Paket ist architekturunabhängig (`Architecture: all`) und deckt damit automatisch amd64, arm64, armhf und i386 ab:

::::ol
:::li Repository hinzufügen
```sh
echo "deb [trusted=yes] https://www.x-cmd.com/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/x-cmd.list
```
:::
:::li Aktualisieren und installieren
```sh
sudo apt update
sudo apt install -y x-cmd
```
:::
::::


#### Direkter .deb-Download

Wenn das Hinzufügen eines Repositories unbequem ist, lade das `.deb` von GitHub Releases herunter:

```sh
curl -LO https://github.com/x-cmd/x-cmd/releases/latest/download/x-cmd_0.10.10_all.deb
sudo apt install ./x-cmd_0.10.10_all.deb
```

Nach erfolgreicher Installation aktivieren:

```sh
x-cmd
```

### RPM (Fedora)

x-cmd hat über [Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) die Aufnahme in die offiziellen Fedora-Repositories beantragt. Besonderer Dank an Artur Frenszek-Iwicki (Fedora-Packer) für die Zeit, die er für das Review und die Beratung investiert hat.

Der Antrag läuft noch; aktueller Stand:

1. Ein regelkonformes `.rpm`-Paket bauen, mit mehreren Review-Durchläufen. Die zuletzt eingereichte Version ist v0.10.10.

2. Vor der offiziellen Aufnahme sind die aktuellen Builds über das offizielle [COPR `x-cmd/x-cmd`](https://copr.fedorainfracloud.org/coprs/x-cmd/x-cmd) von Fedora verfügbar, für Fedora 44 / CentOS Stream 10 / Fedora rawhide.

Wenn du mit dem Fedora-Paketieren vertraut bist, unterstütze gerne beim Review oder empfehle einen Sponsor — antworte auf [Bug 2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). **Danke an jeden Entwickler, der dazu beiträgt, dass x-cmd in den Mainstream-Distributionen ankommt.**

Details zur Nutzung und Paketierung des x-cmd-RPM-Pakets findest du unter [x-cmd.com/rpm](https://x-cmd.com/rpm/).

#### Installation über COPR (empfohlen)

COPR ist Fedoras offizieller Dienst für Build und Verteilung von Fremdsoftware, wird von der Fedora-Infrastruktur automatisch signiert und benötigt keine zusätzliche Vertrauenskonfiguration:

::::ol
:::li COPR-Repository aktivieren
```sh
sudo dnf copr enable x-cmd/x-cmd
```
:::
:::li x-cmd installieren
```sh
sudo dnf install x-cmd
```
:::
::::

Nach erfolgreicher Installation aktivieren:

```sh
x-cmd
```


### APK (Alpine)

x-cmd hat über [MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) die Aufnahme in die offiziellen Alpine-Repositories beantragt. Besonderer Dank an [@qaqland](https://gitlab.alpinelinux.org/qaqland) und [@Sertonix](https://gitlab.alpinelinux.org/Sertonix) für die Zeit, die sie für das Review und die Beratung investiert haben.

Der Antrag läuft noch; aktueller Stand:

1. Ein regelkonformes `APKBUILD` bauen und die CI-Build-Checks bestehen.

2. Ein offizielles apk-Repository mit GPG-Signaturen aufsetzen. Das Gerüst [`x-cmd/apk`](https://github.com/x-cmd/apk) steht; die Signierung wird ergänzt.

Wenn du mit dem Alpine-Paketieren vertraut bist, unterstütze gerne beim Review oder empfehle einen Sponsor — antworte auf [!104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). **Danke an jeden Entwickler, der dazu beiträgt, dass x-cmd in den Mainstream-Distributionen ankommt.**

#### Offizielles apk-Repository (empfohlen)

x-cmd liefert ein offizielles apk-Repository unter [`https://www.x-cmd.com/apk/`](https://github.com/x-cmd/apk), mit einem einzigen architekturunabhängigen Paket:

::::ol
:::li Repository hinzufügen
```sh
echo "https://www.x-cmd.com/apk/" | sudo tee -a /etc/apk/repositories
```
:::
:::li Aktualisieren und installieren
```sh
sudo apk update
sudo apk add --allow-untrusted x-cmd
```
:::
::::

:::tip
Das Repository ist noch nicht GPG-signiert, die Installation erfordert daher `--allow-untrusted`; diese Option kann entfernt werden, sobald die Signierung aktiv ist.
:::

Nach erfolgreicher Installation aktivieren:

```sh
x-cmd
```

### AUR (ArchLinux)

[![Arch AUR Version](https://img.shields.io/aur/version/x-cmd?logo=archlinux&style=flat&colorA=18181B&colorB=107fbc&label=AUR)](https://aur.archlinux.org/packages/x-cmd)

x-cmd ist derzeit in der [AUR](https://aur.archlinux.org/packages/x-cmd) veröffentlicht und wird direkt vom x-cmd-Team gepflegt. Langfristiges Ziel ist die Aufnahme in die offiziellen Arch-Repositories (direkt über `pacman` installierbar), was einen Trusted User oder Entwickler erfordert, der als Sponsor bereitsteht.

Aktueller Stand:

1. Das AUR-Paket wird aktiv gepflegt und mit den x-cmd-Releases synchron gehalten.

2. Ob ein AUR-Paket reif genug für die offiziellen Repositories ist, hängt für die Arch-Community im Wesentlichen von zwei Dingen ab: der Anzahl der AUR-Stimmen (ab etwa 10 Stimmen richtet sich die Aufmerksamkeit von TU/Dev) und der Bereitschaft eines TU/Dev, das Sponsoring zu übernehmen. Beides erfordert kein Review und kann nebenbei erledigt werden.

Wenn du x-cmd installiert hast, stimme gern auf der [AUR-Seite](https://aur.archlinux.org/packages/x-cmd) ab; wenn du Arch-TUs oder Entwickler kennst, bitte sie, x-cmd weiterzuempfehlen. **Danke an jeden Entwickler, der dazu beiträgt, dass x-cmd in den Mainstream-Distributionen ankommt.**

::::ol
:::li Installationsbefehl ausführen
```sh
sudo yay -S x-cmd
# oder
sudo paru -S x-cmd
```
:::
:::li Nach erfolgreicher Installation in der aktuellen Benutzerumgebung aktivieren <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::


## Weitere Installationsmöglichkeiten

::::ul
:::li Docker-Container
In minimalen Linux-Container-Umgebungen ohne vorinstalliertes `curl` oder `wget` kannst du Folgendes verwenden:

```bash
x docker run -x -it <container name or id>
x docker setup <container name or id>
```

- Referenz: [Docker-Modul-Dokumentation](/de/mod/docker.md)
:::

:::li SSH-Ferninstallation
Bringe das x-cmd-All-in-One-Installationspaket per scp in das Benutzerverzeichnis des entfernten Servers und stoße das Entpacken und die automatische Konfiguration an.

- Referenz: [Air-Gap-Installation](/de/start/airgap.md)
:::
::::

## Weitere Systempaketmanager

| Paketmanager | Status | Nachverfolgung |
|---------|------|------|
| apt | In Prüfung | [Debian](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644), [Kali](https://bugs.kali.org/view.php?id=9101) |
| apk | In Prüfung | [Alpine MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) |
| pacman | In Prüfung | [Arch-AUR-Seite](https://aur.archlinux.org/packages/x-cmd) |
| dnf | In Prüfung | [Red Hat Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) |

## FAQ

### F: Wie aktualisiere ich x-cmd?

Führe `x upgrade` aus:

```bash
x upgrade
```

Oder führe das Installationsskript erneut aus:

```bash
eval "$(curl https://get.x-cmd.com)"
```

Beim Upgrade werden ältere x-cmd-Versionen nicht gelöscht, und andere offene Shell-Umgebungen sind nicht betroffen. Siehe [Upgrade-Dokumentation](/de/start/upgrade.md).


### F: Wie deinstalliere ich x-cmd?

Führe aus:

```bash
x uninstall self
```

Das entfernt das Verzeichnis `~/.x-cmd.root` und löscht die x-cmd-Ladebefehle aus den Shell-Konfigurationsdateien (z. B. `~/.bashrc`).

Stelle sicher, dass keine aktiven Prozesse x-cmd aufrufen, bevor du deinstallierst. Siehe [Deinstallationsdokumentation](/de/start/uninstall.md).
