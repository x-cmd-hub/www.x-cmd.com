---
url: /de/mod/luarocks.md
---
# x luarocks

Erweiterungsmodul für luarocks


::: tip
Führen Sie `x luarocks help` aus, um die Hilfe zu den nativen luarocks-Befehlen zu erhalten
:::


## Beispiele

lua-cjson-Module installieren

```sh
x luarocks i lua-cjson
```

lua-cjson-Module entfernen

```sh
x luarocks remove lua-cjson
```

Den Server luarocks.cn verwenden, um den Zugriff auf https://luarocks.org zu beschleunigen

```sh
x luarocks install lua-cjson --server https://luarocks.cn
```
## Einführung



`x luarocks` ist ein erweitertes Modul für den Befehl luarocks. Im Kern geht es darum, die Installationskonfiguration von luarocks zu vereinfachen und die Nutzungserfahrung mit luarocks zu verbessern.



## Von dem Modul x luarocks verwendete luarocks-Version



`x luarocks` ruft standardmäßig das luarocks auf, das der Nutzer gerade benutzt. Ist luarocks in der Umgebung des Nutzers nicht verfügbar, installiert und startet das `x luarocks`-Modul das [vom Paketsystem von x-cmd bereitgestellte luarocks](https://x-cmd.com/pkg/luarocks), und zwar in Version 3.11.0.



Das vom x-cmd-Paketsystem bereitgestellte luarocks verwendet standardmäßig lua 5.4.6, ebenfalls aus dem x-cmd-Paketsystem. Du kannst die entsprechende Konfiguration von luarocks anpassen, um eine andere lua-Version zu wählen.

Auf **Windows-Plattformen** ist das vom x-cmd-Paketsystem bereitgestellte luarocks das offiziell vorkompilierte luarocks von LuaRocks;

auf **Linux-Plattformen** und **MacOS-Plattformen** lädt das x-cmd-Paketsystem den offiziellen Quellcode von LuaRocks herunter und nutzt [das von cosmo bereitgestellte make](https://x-cmd.com/mod/cosmo), um luarocks zu kompilieren und zu installieren.



## Abhängigkeiten der luarocks-install-Funktion, etwa gcc, unzip und ähnliche Werkzeuge



`x luarocks install` ruft standardmäßig gcc, unzip und andere Werkzeuge auf, die der Nutzer gerade benutzt. Sind diese Werkzeuge in der Umgebung des Nutzers nicht verfügbar, bieten wir mit `x lua ensurecc` + `x cosmo use unzip` eine Alternative. Damit richtest du die Umgebung schnell ein, ohne **Root-Rechte** zu brauchen, und die Lösung funktioniert auf **Windows-Plattformen**, **Linux-Plattformen** und **MacOS-Plattformen**.

Details zu `x lua ensurecc` und `x cosmo use unzip` findest du unter [x-cmd mod](https://x-cmd.com/mod/).

## Verwendung

```sh
x luarocks [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | erweitert den Subbefehl oder die Optionen von `luarocks` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x luarocks open](#x-luarocks-open) | Informationen über luarocks oder Lua-Module im Browser anzeigen |
| [x luarocks install](#x-luarocks-install) | Lua-Module installieren |
| [x luarocks proxy](#x-luarocks-proxy) | Den aktuell für luarocks verwendeten Proxy anzeigen oder ändern |
| [x luarocks admin](#x-luarocks-admin) | LuaRocks-Repositorien mit luarocks-admin verwalten |
| [x luarocks help](#x-luarocks-help) | Hilfe zu Befehlen anzeigen. |
| [x luarocks completion](#x-luarocks-completion) | Ein Shell-Auto-Vervollständigungsskript ausgeben. |
| [x luarocks build](#x-luarocks-build) | Einen rock bauen/kompilieren. |
| [x luarocks config](#x-luarocks-config) | Informationen zur LuaRocks-Konfiguration abfragen. |
| [x luarocks doc](#x-luarocks-doc) | Dokumentation eines installierten rock anzeigen. |
| [x luarocks download](#x-luarocks-download) | Eine bestimmte rock-Datei von einem Rocks-Server herunterladen. |
| [x luarocks init](#x-luarocks-init) | Ein Verzeichnis für ein Lua-Projekt mit LuaRocks initialisieren. |
| [x luarocks lint](#x-luarocks-lint) | Syntax eines rockspec prüfen. |
| [x luarocks list](#x-luarocks-list) | Aktuell installierte rocks auflisten. |
| [x luarocks make](#x-luarocks-make) | Ein Paket im aktuellen Verzeichnis mittels eines rockspec kompilieren. |
| [x luarocks new_version](#x-luarocks-new-version) | Automatisch ein rockspec für eine neue Version eines rock schreiben. |
| [x luarocks pack](#x-luarocks-pack) | Einen rock erstellen, Quellen oder Binärdateien packend. |
| [x luarocks path](#x-luarocks-path) | Den aktuell konfigurierten Paketpfad zurückgeben. |
| [x luarocks purge](#x-luarocks-purge) | Alle installierten rocks aus einem Tree entfernen. |
| [x luarocks remove](#x-luarocks-remove) | Einen rock deinstallieren. |
| [x luarocks search](#x-luarocks-search) | Die LuaRocks-Server abfragen. |
| [x luarocks show](#x-luarocks-show) | Informationen über einen installierten rock anzeigen. |
| [x luarocks test](#x-luarocks-test) | Die Testsuite im aktuellen Verzeichnis ausführen. |
| [x luarocks unpack](#x-luarocks-unpack) | Den Inhalt eines rock entpacken. |
| [x luarocks upload](#x-luarocks-upload) | Ein rockspec in das öffentliche rocks-Repository hochladen. |
| [x luarocks which](#x-luarocks-which) | Angeben, welche Datei zu einem Modulnamen gehört. |
| [x luarocks write_rockspec](#x-luarocks-write-rockspec) | Eine Vorlage für eine rockspec-Datei schreiben. |


### x luarocks open

Informationen über luarocks oder Lua-Module im Browser anzeigen


- **Verwendung**:

```sh
x luarocks open [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--home` | Die offizielle Homepage von luarocks anzeigen |
| `--gh` | Das GitHub-Repository von luarocks anzeigen |
| `--search` | Lua-Module in luarocks suchen |


### x luarocks install

Lua-Module installieren


- **Verwendung**:

```sh
x luarocks install|i <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lua-Module |


### x luarocks proxy

Den aktuell für luarocks verwendeten Proxy anzeigen oder ändern


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x luarocks proxy ls](#x-luarocks-proxy-ls) | Den von luarocks verwendeten Proxy auflisten |
| [x luarocks proxy use](#x-luarocks-proxy-use) | Den von luarocks verwendeten Proxy festlegen |
| [x luarocks proxy unuse](#x-luarocks-proxy-unuse) | Den von luarocks verwendeten Proxy deaktivieren |
| [x luarocks proxy try](#x-luarocks-proxy-try) | Einen nur für die aktuelle Shell gültigen Proxy festlegen |
| [x luarocks proxy untry](#x-luarocks-proxy-untry) | Einen nur für die aktuelle Shell gültigen Proxy deaktivieren |


### x luarocks proxy ls

Den von luarocks verwendeten Proxy auflisten


- **Verwendung**:

```sh
x luarocks proxy|--xproxy ls
```

### x luarocks proxy use

Den von luarocks verwendeten Proxy festlegen


- **Verwendung**:

```sh
x luarocks proxy|--xproxy use
```

### x luarocks proxy unuse

Den von luarocks verwendeten Proxy deaktivieren


- **Verwendung**:

```sh
x luarocks proxy|--xproxy unuse
```

### x luarocks proxy try

Einen nur für die aktuelle Shell gültigen Proxy festlegen


- **Verwendung**:

```sh
x luarocks proxy|--xproxy try
```

### x luarocks proxy untry

Einen nur für die aktuelle Shell gültigen Proxy deaktivieren


- **Verwendung**:

```sh
x luarocks proxy|--xproxy untry
```

### x luarocks admin

LuaRocks-Repositorien mit luarocks-admin verwalten


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x luarocks admin help](#x-luarocks-admin-help) | Hilfe zu Befehlen anzeigen. |
| [x luarocks admin completion](#x-luarocks-admin-completion) | Ein Shell-Auto-Vervollständigungsskript ausgeben. |
| [x luarocks admin add](#x-luarocks-admin-add) | Ein rock oder rockspec zu einem rocks-Server hinzufügen. |
| [x luarocks admin make_manifest](#x-luarocks-admin-make-manifest) | Eine Manifest-Datei für ein Repository kompilieren. |
| [x luarocks admin refresh_cache](#x-luarocks-admin-refresh-cache) | Lokalen Cache eines entfernten rocks-Servers aktualisieren. |
| [x luarocks admin remove](#x-luarocks-admin-remove) | Einen rock oder rockspec von einem rocks-Server entfernen. |


### x luarocks admin help

Hilfe zu Befehlen anzeigen.


- **Verwendung**:

```sh
x luarocks admin help
```

### x luarocks admin completion

Ein Shell-Auto-Vervollständigungsskript ausgeben.


- **Verwendung**:

```sh
x luarocks admin completion
```

### x luarocks admin add

Ein rock oder rockspec zu einem rocks-Server hinzufügen.


- **Verwendung**:

```sh
x luarocks admin add
```

### x luarocks admin make_manifest

Eine Manifest-Datei für ein Repository kompilieren.


- **Verwendung**:

```sh
x luarocks admin make_manifest
```

### x luarocks admin refresh_cache

Lokalen Cache eines entfernten rocks-Servers aktualisieren.


- **Verwendung**:

```sh
x luarocks admin refresh_cache
```

### x luarocks admin remove

Einen rock oder rockspec von einem rocks-Server entfernen.


- **Verwendung**:

```sh
x luarocks admin remove
```

### x luarocks help

Hilfe zu Befehlen anzeigen.


- **Verwendung**:

```sh
x luarocks help
```

### x luarocks completion

Ein Shell-Auto-Vervollständigungsskript ausgeben.


- **Verwendung**:

```sh
x luarocks completion
```

### x luarocks build

Einen rock bauen/kompilieren.


- **Verwendung**:

```sh
x luarocks build
```

### x luarocks config

Informationen zur LuaRocks-Konfiguration abfragen.


- **Verwendung**:

```sh
x luarocks config
```

### x luarocks doc

Dokumentation eines installierten rock anzeigen.


- **Verwendung**:

```sh
x luarocks doc
```

### x luarocks download

Eine bestimmte rock-Datei von einem Rocks-Server herunterladen.


- **Verwendung**:

```sh
x luarocks download
```

### x luarocks init

Ein Verzeichnis für ein Lua-Projekt mit LuaRocks initialisieren.


- **Verwendung**:

```sh
x luarocks init
```

### x luarocks lint

Syntax eines rockspec prüfen.


- **Verwendung**:

```sh
x luarocks lint
```

### x luarocks list

Aktuell installierte rocks auflisten.


- **Verwendung**:

```sh
x luarocks list
```

### x luarocks make

Ein Paket im aktuellen Verzeichnis mittels eines rockspec kompilieren.


- **Verwendung**:

```sh
x luarocks make
```

### x luarocks new_version

Automatisch ein rockspec für eine neue Version eines rock schreiben.


- **Verwendung**:

```sh
x luarocks new_version
```

### x luarocks pack

Einen rock erstellen, Quellen oder Binärdateien packend.


- **Verwendung**:

```sh
x luarocks pack
```

### x luarocks path

Den aktuell konfigurierten Paketpfad zurückgeben.


- **Verwendung**:

```sh
x luarocks path
```

### x luarocks purge

Alle installierten rocks aus einem Tree entfernen.


- **Verwendung**:

```sh
x luarocks purge
```

### x luarocks remove

Einen rock deinstallieren.


- **Verwendung**:

```sh
x luarocks remove
```

### x luarocks search

Die LuaRocks-Server abfragen.


- **Verwendung**:

```sh
x luarocks search
```

### x luarocks show

Informationen über einen installierten rock anzeigen.


- **Verwendung**:

```sh
x luarocks show
```

### x luarocks test

Die Testsuite im aktuellen Verzeichnis ausführen.


- **Verwendung**:

```sh
x luarocks test
```

### x luarocks unpack

Den Inhalt eines rock entpacken.


- **Verwendung**:

```sh
x luarocks unpack
```

### x luarocks upload

Ein rockspec in das öffentliche rocks-Repository hochladen.


- **Verwendung**:

```sh
x luarocks upload
```

### x luarocks which

Angeben, welche Datei zu einem Modulnamen gehört.


- **Verwendung**:

```sh
x luarocks which
```

### x luarocks write_rockspec

Eine Vorlage für eine rockspec-Datei schreiben.


- **Verwendung**:

```sh
x luarocks write_rockspec
```