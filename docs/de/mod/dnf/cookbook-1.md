---
url: /de/mod/dnf/cookbook-1.md
---

# x dnf - Verbessere dein Paketmanagement auf Fedora/CentOS

Für Nutzer von Fedora oder CentOS (und anderen RPM-basierten Distributionen) ist `dnf` ein unverzichtbares Werkzeug für die tägliche Paketverwaltung. Der Befehl `x dnf` erweitert das native `dnf` um eine Reihe von Verbesserungen, die gängige Operationen vereinfachen und Effizienz sowie Bedienung verbessern sollen – besonders bei schlechter Netzwerkverbindung oder häufigem Wechsel der Spiegelquelle.

<Terminal demo="/mod/dnf.cn.json" size="large" />

## Interaktive Erkundung: Pakete leicht finden und installieren

Genug vom Ablauf `dnf search` und danach `dnf install`? `x dnf` bietet eine leistungsfähige interaktive Oberfläche, in der du Paketsuche, Informationsanzeige und Installation in einer Ansicht erledigst.

Gib einfach im Terminal ein:

```bash
x dnf
```

Standardmäßig startet `x dnf` eine auf `fzf` basierende Fuzzy-Suche-Oberfläche (sofern `fzf` auf deinem System installiert ist). Du kannst direkt Stichwörter eingeben, um die Paketliste zu filtern.

::: tip
Falls `fzf` auf dem System nicht installiert ist, weicht `x dnf` automatisch auf `dmenu` oder andere Alternativen aus.
:::

In dieser Oberfläche:

::::ul
:::li **Echtzeit-Suche**: Zeichen eingeben, um die Paketliste in Echtzeit zu filtern.
:::li **Vorschau**: Wenn ein Paket ausgewählt ist, zeigt das rechte Fenster die Ausgabe von `dnf info`, sodass du die Paketdetails schnell erfährst.
:::li **Aktion wählen**: Nach dem Drücken der Eingabetaste, um ein Paket auszuwählen, erscheint ein Menü, in dem du den nächsten Schritt wählst:
   - **Installieren**: Das ausgewählte Paket installieren.
   - **Neu installieren**: Das ausgewählte Paket neu installieren.
   - **Info**: Die detaillierten Paketinformationen erneut ansehen.
   - **Repo durchsuchen**: Die Paketseite auf der Fedora-Packages-Website im Browser öffnen.
   - **dnf --help**: Die native Hilfe von dnf ansehen.
   - **EXIT**: Beenden.
:::

Diese interaktive Oberfläche vereinfacht das Finden und Installieren neuer Software erheblich – besonders wenn du den genauen Paketnamen nicht kennst.

:::
:::
::::

## Komfortable Verwaltung von Spiegelquellen

Der Zugriff auf die offiziellen Fedora-/CentOS-Repositorien aus China kann manchmal langsam sein. Der Wechsel auf eine inländische Spiegelquelle ist eine übliche Optimierung. `x dnf` macht das ganz einfach.

### Verfügbare Spiegelquellen ansehen

`x-cmd` bringt einige häufig genutzte inländische Spiegelquellen mit. Du kannst sie mit folgendem Befehl auflisten:

```bash
x dnf mirror ls
```

Die Ausgabe sieht so aus:

```
Code       Url                                      Name
ali        https://mirrors.aliyun.com               Aliyun Mirror
huawei     https://mirrors.huaweicloud.com          Huawei Cloud Mirror
tuna       https://mirrors.tuna.tsinghua.edu.cn     Tsinghua University Mirror
ustc       https://mirrors.ustc.edu.cn              USTC Mirror
bfsu       https://mirrors.bfsu.edu.cn              Beijing Foreign Studies University Mirror
```

Hier werden Spiegelcode, URL und Name aufgelistet.

### Spiegelquelle mit einem Klick wechseln

Du willst auf den Aliyun-Spiegel wechseln? Führe einfach aus:

```bash
x dnf mirror set ali
```

`x dnf` übernimmt dabei automatisch die folgenden Schritte:

::::ol
:::li **Sicherung**: Sichert die aktuellen Dateien `/etc/yum.repos.d/fedora.repo` und `/etc/yum.repos.d/fedora-updates.repo` (falls du sie wiederherstellen musst).
:::li **Konfiguration ändern**: Ändert die Konfigurationsdateien der Repositorien, kommentiert die `metalink`-Zeilen aus und aktiviert und ändert `baseurl`, sodass es auf die Adresse des entsprechenden Aliyun-Spiegels zeigt.
:::li **Berechtigungen**: Wenn der aktuelle Benutzer keine direkten Rechte zum Ändern der Konfigurationsdateien hat, fragt `x dnf` nach und führt die Änderung mit `sudo` aus.
:::li **Cache aktualisieren**: Führt automatisch `dnf clean all` und `dnf makecache --refresh` aus, um den alten Cache zu leeren und die neue Spiegelquelle zu übernehmen.
:::

::: warning
Der Wechsel der Spiegelquelle verändert die Konfigurationsdateien der System-Repositorien. Verstehe bitte vorher die Auswirkungen dieser Änderungen. `x dnf` sichert die Originalkonfigurationsdateien automatisch; du kannst sie bei Bedarf manuell wiederherstellen.
:::

Ebenso kannst du `ali` durch `tuna`, `huawei` oder andere Codes ersetzen, die `x dnf mirror ls` auflistet, um zur entsprechenden Spiegelquelle zu wechseln.

:::
:::
:::
::::

## Zusammenfassung

`x dnf` ist ein mächtiger Helfer für das native `dnf` und verbessert Effizienz sowie Komfort der Paketverwaltung auf Fedora-/CentOS-Systemen deutlich – durch einen interaktiven Paketbrowser und eine extrem vereinfachte Verwaltung der Spiegelquellen. Ob beim schnellen Finden und Installieren von Software oder beim Optimieren der Downloadgeschwindigkeit: `x dnf` spart dir spürbar Zeit und Mühe. Probiere `x dnf` jetzt aus und genieße flüssigeres Paketmanagement!
