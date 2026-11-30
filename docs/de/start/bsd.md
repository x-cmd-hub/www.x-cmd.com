---
url: /de/start/bsd.md
---

# BSD

🎯 Dieses Dokument beschreibt, wie du `x-cmd` auf `BSD`-Systemen wie `FreeBSD`, `OpenBSD` und `NetBSD` installierst.

:::warning
Die Unterstützung von `x-cmd` für `BSD`-Systeme befindet sich noch in Entwicklung
:::

## FreeBSD

```sh
eval "$(fetch -o - https://get.x-cmd.com)"
```

Status: Die Installation klappt, aber einige Module funktionieren nicht richtig.

## OpenBSD

```sh
eval "$(ftp -o - https://get.x-cmd.com)"
```

Status:
- Das Entpacken mit dem tar-Befehl braucht noch eine Lösung
- OpenBSD nutzt ksh; Unterstützung auf Bibliotheksebene gibt es derzeit nicht. Als Laufzeitumgebung wird automatisch ein portables bash heruntergeladen

## NetBSD

Status: Die Entwicklungsumgebung muss noch vorbereitet werden.

## FAQ

:::details Installation per SSH-Fernbereitstellung {open}
Wenn du dich per ssh mit dem Zielhost verbindest, kannst du die Methode der entfernten Installation über ssh nutzen.

Das Prinzip ist, das x-cmd-All-in-one-Installationspaket per scp in das Benutzerverzeichnis des entfernten Servers zu übertragen und damit die Entpackung und die automatische Konfiguration auszulösen.
:::
