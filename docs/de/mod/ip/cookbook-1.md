---
url: /de/mod/ip/cookbook-1.md
---

<Terminal demo="/cookbook/mod/ip.1.en.json" size="large" />

# x ip (1) - Lokale IP-Adresse und Netzwerkinformationen abrufen

## Lokale Netzwerk- und öffentliche IP-Adressen abrufen

Je nach Betriebssystem brauchst du unterschiedliche Befehle, um an die Informationen zur lokalen IP-Adresse zu kommen – in manchen Fällen musst du sogar noch zusätzliche Werkzeuge über einen Paketmanager installieren.

Um das zu vereinfachen, liefert `x-cmd` den Befehl `x ip`, damit du auf allen Betriebssystemen dasselbe Erlebnis hast.

::::ul
::: li `x ip` ausführen

```sh
x ip
```

:::
::: li ![x ip](/de/image/mod/ip.1_1.webp)
:::
::::

Nach dem Ausführen erkennt der Befehl automatisch deine aktuelle lokale Netzwerk-IP-Adresse und deine öffentliche IP-Adresse und zeigt beide an – so kannst du schnell nachsehen und den Netzwerkstatus prüfen.

::: tip
Der Befehl erkennt die aktuelle Netzwerkumgebung automatisch, ganz ohne manuelle Konfiguration oder zusätzliche Installationen.
:::

## Geolokalisierung der öffentlichen IP abrufen

`x ip` unterstützt über den Dienst `ipinfo.io` die Abfrage des geografischen Standorts einer bestimmten IP-Adresse.

Der folgende Befehl zeigt die Geolokalisierungsdaten der öffentlichen IP deines Rechners an, etwa Land, Stadt und mehr.

::::ul
::: li Geolokalisierung deiner öffentlichen IP

```sh
x ip geolite
```

:::
::::

Zusätzlich kannst du die Standortinformationen beliebiger anderer IP-Adressen abfragen, um die geografische Verteilung von Netzwerkverbindungen zu analysieren.

::::ul
::: li Geolokalisierung einer bestimmten IP

```sh
x ip geolite 8.8.8.8
x ip geolite 185.199.108.153
```

:::
::::

::: tip
Gängige IP-Adressen öffentlicher DNS-Server eignen sich ebenfalls, um den Geolokalisierungsdienst zu testen, etwa Googles `8.8.8.8` und GitHubs `185.199.108.153`.
:::

## Aktive Hosts im selben Netzwerk auflisten

`x ip` bringt eine einfache IP-Scanfunktion mit, mit der du schnell aktive Hosts im selben lokalen Netzwerk findest.

Der folgende Befehl scannt zum Beispiel alle aktiven Hosts im Subnetz `192.168.89.0/24` und zeigt ihre IP-Adressen an – praktisch, um Geräte im lokalen Netzwerk zu finden oder Netzwerkprobleme zu beheben.

::::ul
::: li Aktive Hosts im LAN scannen

```sh
x ip map 192.168.89.0/24
```

:::
::: li ![x ip map](/de/image/mod/ip.1_2.webp)
:::
::::

::: tip
Die Funktion zum Scannen lokaler Netzwerke eignet sich für gängige `/24`-Subnetze. Für andere Netze passt du die Parameter bitte an deine tatsächliche Netzwerkkonfiguration an.
:::

---
[Mehr] Mehr zum ip-Modul erfährst du auf der offiziellen x-cmd-Website - x-cmd.com/mod/ip
