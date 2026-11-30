---
url: /de/mod/apt/cookbook-1.md
---

# x apt - Schlaueres Paketmanagement für Debian/Ubuntu

Wenn du häufig auf Debian, Ubuntu oder deren Ableitungen (wie Kali, Raspberry Pi OS) arbeitest, ist dir der Befehl `apt` sicher vertraut. Aber hast du je das Gefühl gehabt, dass das native `apt` etwas umständlich ist, wenn du Pakete suchst, auf einen inländischen Spiegel wechselst oder nach Sicherheitslücken suchst? `x apt` ist genau dafür geboren! Es enthält die gesamte Funktionalität von `apt` und bringt zahlreiche Verbesserungen mit, die deinen Paketmanagement-Workflow effizienter und angenehmer machen.

<Terminal demo="/cookbook/mod/apt.1.cn.json" size="large" />

## Funktionsübersicht

::::ul
:::li Interaktive Erkundung
Vergiss die Informationsflut aus `apt search`. Mit der von `fzf` oder `pick` angetriebenen Oberfläche findest, siehst und wählst du Pakete ganz leicht aus.
:::

:::li Spiegelwechsel per Klick
Gängige inländische Spiegel (Alibaba, Tsinghua, USTC usw.) sind eingebaut. `x apt mirror` lässt dich mühelos wechseln, ohne `sources.list` von Hand zu bearbeiten.
:::

:::li Sicherheitsscan
`osv-scanner` ist integriert. `x apt osv` durchsucht installierte Pakete mit einem Befehl nach bekannten Schwachstellen und schützt so dein System.
:::

:::li Intelligenter Proxy
`x apt proxy` macht es einfacher, Netzwerk-Proxys für `apt`-Operationen einzurichten und zu verwalten.
:::

:::li Nahtlose sudo
Für Operationen, die Root-Rechte brauchen (Installation, Updates, Spiegelwechsel), setzt `x apt` intelligent `sudo` ein – du musst es nicht selbst davor setzen.
:::
::::

## Interaktive Erkundung: Software durchstöbern wie in einem App-Store

Müde vom Scrollen durch die Ergebnisse von `apt search`? Führe einfach `x apt` (oder `x apt fz`) aus und probiere es aus!

```sh
x apt
```

Das startet eine interaktive Oberfläche auf Basis von `fzf` (sofern deine Umgebung das unterstützt). Du kannst:

1.  **Echtzeitsuche:** Tippe Schlüsselwörter, und die Liste filtert sich dynamisch ein.
2.  **Detailvorschau:** Wähle ein Paket aus, und rechts zeigt `apt show` die Informationen inklusive Beschreibung, Version und Abhängigkeiten – mit Syntaxhervorhebung zum angenehmen Lesen.
3.  **Schnellaktionen:** Nach der Auswahl erscheint ein Menü, in dem du den nächsten Schritt wählst: installieren, neu installieren, Details ansehen oder sogar die offizielle Repository-Seite des Pakets aufrufen.

![x apt](/de/image/mod/apt.1_1.webp)

Diese interaktive Herangehensweise steigert die Effizienz beim Finden und Auswählen der Software, die du installieren willst, erheblich.

## Kein manueller Spiegelwechsel mehr: Einfach auf inländische Spiegel umschalten

In heimischen Netzwerkumgebungen sind die offiziellen `apt`-Quellen nicht immer ideal. `x apt mirror` macht das Umschalten der Spiegelquelle einfacher denn je.

Zuerst siehst du, welche Spiegel unterstützt werden:

```sh
x apt mirror ls
```

Du bekommst eine Liste wie diese, mit gängigen inländischen Mirror-Sites und ihren Kürzeln:

```
Code          Url                                  Name
ali           mirrors.aliyun.com                   Alibaba Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
bfsu          mirrors.bfsu.edu.cn                  BFSU
ustc          mirrors.ustc.edu.cn                  USTC
tencent       mirrors.tencent.com                  Tencent Cloud
```

Du möchtest auf den Tsinghua-Spiegel wechseln? Führe einfach aus:

```sh
x apt mirror set tuna
```

`x apt` sichert automatisch deine aktuelle Quellenkonfiguration und ändert dann je nach System (Ubuntu/Debian/Kali/Raspberry Pi) und Architektur intelligent `/etc/apt/sources.list` oder die zugehörigen Dateien, wobei die offiziellen Quellen durch Tsinghua ersetzt werden (Sicherheitsupdate-Quellen bleiben in der Regel offiziell oder nutzen bestimmte Spiegel). Zum Schluss läuft automatisch `apt update`, um die Paketliste zu aktualisieren. Der komplette Ablauf kommt ohne manuelles Bearbeiten von Dateien aus – alles in einem Schritt! Zurück zur vorherigen Konfiguration geht es mit `x apt mirror unset`.

## Sicherheitsscan des Systems: Probleme verhindern, bevor sie entstehen

Gibt es bekannte Schwachstellen in den auf deinem System installierten Paketen? `x apt osv` hilft dir beim Prüfen.

```sh
x apt osv
```

Dieser Befehl ruft das leistungsfähige Werkzeug `osv-scanner` auf, um alle per `dpkg` installierten Pakete (also die von `apt` verwalteten) zu scannen und sie mit der OSV-Datenbank (Open Source Vulnerability) abzugleichen, wobei gefundene Sicherheitslücken aufgelistet werden. Für die Sicherheit von Servern oder Entwicklungsumgebungen ist das entscheidend.

::: tip
`x apt` verbessert das native `apt` durch diese sorgfältig gestalteten Funktionen deutlich. Es behält alle Fähigkeiten von `apt` (du kannst weiterhin `x apt update`, `x apt upgrade`, `x apt remove <package>` usw. verwenden) und macht dich durch die interaktive Oberfläche, die bequeme Spiegel- und Proxy-Verwaltung sowie den Sicherheitsscan deutlich effizienter im Umgang mit der Debian/Ubuntu-Paketverwaltung.
:::

Probier `x apt` jetzt aus und erlebe schlaueres, effizienteres Paketmanagement auf der Kommandozeile!
