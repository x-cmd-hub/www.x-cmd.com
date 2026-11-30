---
url: /de/mod/apk/cookbook-1.md
---

# x apk - Erweiterung für den Alpine-Linux-Paketmanager

Alpine Linux wird wegen seines schlanken und sicheren Konzepts geschätzt, und `apk` als offizieller Paketmanager ist ebenso knapp und effizient. Manchmal möchtest du aber eine benutzerfreundlichere Bedienung, leichteres Umschalten von Spiegeln und einen proaktiveren Sicherheitsschutz. `x apk` ist genau dafür gedacht und bringt dir auf dem nativen `apk` aufbauend ein ganz neues Erlebnis.

<Terminal demo="/cookbook/mod/apk.1.cn.json" size="large" />

## Interaktive Erkundung: Pakete durchstöbern wie in einem App-Store

Vergiss die Tage, an denen du dir exakte Paketnamen einprägen musstest! Führe einfach `x apk` aus, und du landest in einer interaktiven Oberfläche zum Durchstöbern von Paketen (standardmäßig mit dem mächtigen Werkzeug `fzf`). Dort kannst du:

*   **Unscharfe Suche:** Tippe Schlüsselwörter in Echtzeit und filtere die Paketliste dynamisch ein.
*   **Live-Vorschau:** Wähle ein Paket aus, und rechts erscheinen sofort die genauen Details.
*   **Bequeme Aktionen:** Nach der Auswahl kannst du direkt installieren oder weitere Informationen ansehen.

> Falls `fzf` bei dir nicht installiert ist, lädt `x-cmd` es beim Ausführen von `x apk` automatisch herunter und startet es – eine manuelle Vorinstallation ist nicht nötig.

```sh
x apk
```

![x apk](/de/image/mod/apk.1_1.webp)

Dieser interaktive Weg senkt die Hürde beim Suchen und Installieren von Paketen erheblich – besonders hilfreich, wenn du den genauen Paketnamen nicht kennst.

## Spiegelwechsel per Klick: Schluss mit langsamen Downloads

In Umgebungen mit heimischem Netzwerk kann die direkte Verbindung zu den offiziellen Alpine-Quellen manchmal langsam sein. `x apk` integriert die Spiegelverwaltung, sodass du leicht auf schnellere Spiegel wechseln kannst.

Welche Spiegelquellen empfohlen werden, siehst du so:

```sh
x apk mirror ls
```

Nach der Ausführung siehst du eine Liste wie diese, mit der offiziellen Quelle und gängigen inländischen Spiegeln wie Alibaba Cloud, Huawei Cloud, Tsinghua University und anderen.

```
Code          Url                                  Name
official      dl-cdn.alpinelinux.org               Official
ali           mirrors.aliyun.com                   Alibaba Cloud
huawei        mirrors.huaweicloud.com              Huawei Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
ustc          mirrors.ustc.edu.cn                  USTC
sjtu          mirrors.sjtug.sjtu.edu.cn            SJTU
```

Hast du deinen Wunschspiegel gefunden (etwa `tuna` der Tsinghua University), genügt ein einziger Befehl für den Wechsel:

```sh
x apk mirror set tuna
```

`x apk` sichert deine bisherige Konfiguration automatisch, ändert die Datei `/etc/apk/repositories` und führt `apk update` aus, um den Index zu aktualisieren. Ab jetzt kannst du blitzschnelle Downloads genießen. Um zur offiziellen Quelle zurückzukehren, nutzt du `x apk mirror unset`.

## Sicherheitsscan: Proaktive Verteidigung, bevor Probleme entstehen

Die Sicherheit der Software-Lieferkette wird immer wichtiger. Gibt es bekannte Schwachstellen in den auf deinem System installierten Paketen? `x apk` bindet `osv-scanner` ein, damit du installierte Pakete und ihre Abhängigkeiten bequem auf Sicherheitslücken prüfen kannst.

```sh
x apk osv
```

Der Befehl analysiert die Datei `/lib/apk/db/installed` und übergibt die Liste der installierten Pakete zur Prüfung an OSV-Scanner. Nach dem Scan meldet er die gefundenen potenziellen Schwachstellen und hilft dir so, Risiken zeitnah einzuschätzen und passende Maßnahmen zu ergreifen (etwa ein Upgrade der Pakete). Für die Systemsicherheit ist das entscheidend.

::: tip
`x apk` verbessert das native `apk` durch seine interaktive Oberfläche, die bequeme Spiegelverwaltung und den integrierten Sicherheitsscan deutlich. Ob du neu bei Alpine bist oder es schon lange nutzt – `x apk` hilft dir, deine Pakete effizienter und sicherer zu verwalten. Probiere es aus!
:::
