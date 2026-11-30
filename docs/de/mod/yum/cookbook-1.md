---
url: /de/mod/yum/cookbook-1.md
---

<Terminal demo="/mod/yum.en.json" size="large" />

# x yum - Der erweiterte yum-Befehl

`yum` ist ein weit verbreiteter Paketmanager auf Linux-Distributionen wie CentOS, Fedora und RHEL. Das `yum`-Modul von `x-cmd` erweitert den nativen Befehl `yum` um eine benutzerfreundlichere interaktive Oberfläche, den Wechsel der Spiegelquelle, die Proxy-Konfiguration und weitere Funktionen, damit die Paketverwaltung bequemer und effizienter wird. Ob du Linux-Einsteiger oder erfahrener Systemadministrator bist: `x yum` hilft dir, mit weniger Aufwand mehr zu erledigen.

## Kernfunktionen

::::ul
:::li Interaktive Paketinstallation (x yum)
Abschied von mühsamer Kommandozeileneingabe! x yum bietet eine intuitive interaktive Liste, in der du verfügbare Pakete ganz bequem ansehen und durchsuchen kannst. Nach der Auswahl eines Pakets kannst du es installieren (install), neu installieren (reinstall), Informationen ansehen (info) oder das Software-Repository durchstöbern. Dieser interaktive Ansatz senkt die Lernkurve für neue Nutzer spürbar und steigert zugleich die Effizienz für erfahrene Anwender
:::

:::li Schnelles Wechseln der Spiegelquelle (x yum mirror)
x yum mirror lässt dich leicht auf inländische Spiegelquellen umschalten (etwa Alibaba Cloud, USTC, Tsinghua University usw.) und erhöht dadurch die Download-Geschwindigkeit der Pakete deutlich
- `x yum mirror ls`: Listet alle verfügbaren Spiegelquellen übersichtlich mit Namen, URLs und Codes auf
- `x yum mirror current`: Zeigt die aktuell verwendete Spiegelquelle, damit du deine Konfiguration nachvollziehen kannst
- `x yum mirror set <mirror-code>`: Wechselt zur angegebenen Spiegelquelle (z. B. x yum mirror set ali)
- `x yum mirror unset`: Setzt auf die offizielle Standardquelle zurück, sodass du bei Bedarf wieder zu den ursprünglichen Einstellungen zurückkehren kannst
:::

:::li Flexible Proxy-Konfiguration (x yum proxy)
x yum proxy hilft dir, die Proxy-Einstellungen von yum bequem zu verwalten – sei es im Firmen-Intranet oder wenn du externe Ressourcen über einen Proxy erreichen musst
- `x yum proxy use <proxy-address>`: Setzt einen globalen Proxy, damit alle yum-Operationen über den angegebenen Proxy laufen
- `x yum proxy unuse`: Hebt die globale Proxy-Konfiguration auf und stellt die direkte Verbindung wieder her
- `x yum proxy try <proxy-address>`: Setzt einen temporären Proxy, der nur für die aktuelle Shell-Sitzung gilt – praktisch zum Testen oder für vorübergehende Bedürfnisse
- `x yum proxy untry`: Bricht den temporären Proxy ab und stellt die vorherige Netzwerkkonfiguration wieder her
- `x yum proxy run <command>`: Führt die angegebenen Befehle in der Proxy-Umgebung aus, damit sie ordnungsgemäß über den Proxy laufen
:::

:::li Nahtlose Integration mit den nativen yum-Befehlen
x yum ist vollständig mit allen nativen yum-Befehlen und -Optionen kompatibel, du musst deine Gewohnheiten also nicht umstellen. Für Befehle, die Root-Rechte benötigen (wie install oder remove), verwendet x yum automatisch sudo – du gibst nur dein Passwort ein, ohne selbst den Benutzer zu wechseln oder sudo voranzustellen
:::
::::

## Installation und Konfiguration

Um das yum-Modul von x-cmd zu nutzen, musst du zuerst x-cmd installieren. Die Installationsanleitung findest du in der offiziellen x-cmd-Dokumentation. Nach der Installation ist x yum sofort einsatzbereit, ganz ohne weitere Konfiguration.

## Detaillierte Anwendungsbeispiele

1. **Interaktive Paketinstallation**:

    ```bash
    x yum
    ```

    Damit öffnet sich eine interaktive Liste. Mit den Pfeiltasten kannst du blättern, mit Stichwörtern suchen und mit der Eingabetaste Pakete auswählen. Danach kannst du installieren, neu installieren, Informationen ansehen und mehr.

2. **Zur Alibaba-Cloud-Spiegelquelle wechseln**:

    ```bash
    x yum mirror set ali
    ```

    Damit wird deine yum-Spiegelquelle auf Alibaba Cloud umgestellt, was die Paket-Downloads beschleunigt.

3. **Aktuelle Spiegelquelle anzeigen**:

    ```bash
    x yum mirror current
    ```
    Zeigt die konkrete Spiegelquellen-Konfiguration, die yum gerade verwendet.

4. **Globalen Proxy setzen**:

    ```bash
    x yum proxy use http://127.0.0.1:8234
    ```

    Leitet den gesamten yum-Verkehr über den Proxy http://127.0.0.1:8234.

5. **Paket curl installieren**:

    ```bash
    x yum install curl
    ```

    Das wirkt genauso wie das native sudo yum install curl, ist aber knapper.

6. **Hilfe zu yum anzeigen**:

    ```bash
    x yum --help
    ```
    oder
    ```bash
    x yum -h
    ```

## FAQ

::::ul
:::li Warum verlangen manche Befehle eine Passworteingabe?
Weil bestimmte yum-Operationen (wie das Installieren oder Entfernen von Paketen) Root-Rechte erfordern. x yum führt diese Befehle intern mit sudo aus, deshalb musst du dein Passwort eingeben
:::

:::li Welche Distributionen unterstützt x yum mirror?
Aktuell unterstützt x yum mirror vor allem CentOS, Fedora und RHEL. Weitere Distributionen sind für eine spätere Unterstützung geplant
:::

:::li Wie aktualisiere ich x-cmd und das yum-Modul?
x-cmd bringt in der Regel einen eigenen Aktualisierungsmechanismus mit. Die Anweisungen zur Aktualisierung findest du in der x-cmd-Dokumentation
:::
::::

## Zusammenfassung

Das yum-Modul von x-cmd verbessert die Benutzbarkeit und Bequemlichkeit von yum deutlich, indem es eine interaktive Oberfläche, den Wechsel der Spiegelquelle, die Proxy-Konfiguration und weitere Funktionen bereitstellt. Ob du Linux-Einsteiger oder erfahrener Systemadministrator bist: x yum macht deine Paketverwaltung leichter und effizienter. Dieser Leitfaden soll dir helfen, schnell mit x yum zu starten und ein besseres Kommandozeilenerlebnis zu genießen!
