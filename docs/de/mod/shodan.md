---
url: /de/mod/shodan.md
---
# x shodan

Die shodan-Kommandozeilen-Schnittstelle wird von x-cmd angetrieben und verwendet hauptsächlich posix shell, awk und curl.


::: tip
- Shodan API-Schlüssel abrufen: https://account.shodan.io/
- In der interaktiven Umgebung kann `x shodan init` zur Initialisierung der Konfiguration verwendet werden. Die Konfiguration wird lokal gespeichert.
- Befehl `x shodan --cfg key=<apikey>` ausführen, um einen Zugriffsschlüssel hinzuzufügen.
:::


## Beispiele

Portinformationen für die IP-Adressen 8.8.8.8 und 1.1.1.1 an den Ports 53/dns-udp und 443/https abrufen

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Die IP-Adressen der angegebenen Hostnamen google.com und facebook.com finden

```sh
x shodan dns res google.com facebook.com
```

Informationen für Hosts mit Port 22 herunterladen

```sh
x shodan host download port:22
```

Die Website von Shodan im Browser öffnen und nach relevanten Informationen zu 8.8.8.8:22 suchen

```sh
x shodan open 8.8.8.8:22
```

Das Internet mit Shodan nach einem 443-Port und https-Protokoll durchsuchen

```sh
x shodan scan add --protocol https --port 443
```

Die Website von Shodan im Browser öffnen und nach relevanten Informationen zu 8.8.8.8:22 suchen

```sh
x shodan open 8.8.8.8:22
```

Shodan verwenden, um nach baidu.com zu suchen und die Ergebnisse nach dem Facet (der Dimension) "80" zu filtern

```sh
x shodan search --facet 80 baidu.com
```

Die IP-Adressen der angegebenen Hostnamen google.com und facebook.com finden

```sh
x shodan dns res google.com facebook.com
```

Ping-Abfragen an die Zielhosts 8.8.8.8 und 4.4.4.4 von mehreren geografischen Standorten

```sh
x shodan geo geoping 8.8.8.8,4.4.4.4
```

DNS-Abfragen an den Zielhost google.com von mehreren geografischen Standorten

```sh
x shodan geo dns google.com
```

Interaktive Benutzeroberfläche zum Anzeigen der Details einer Netzwerkalarmmeldung

```sh
x shodan alert ls
```

Daten in einer Termitentabelle anzeigen

```sh
x shodan alert trigger ll
```

Den angegebenen Auslöser zum angegebenen &lt;Alert ID&gt; hinzufügen. Dieser Auslöser überwacht Port 22 des Zielhosts 8.8.8.8.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Shodan verwenden, um einige Daten zu Apple herunterzuladen (Standard ist die Datei x_shodan_data.json)

```sh
x shodan download --limit 10 apple
```

Portinformationen aus den heruntergeladenen Daten extrahieren und in CSV-Format ausgeben

```sh
x shodan host csv -f x_shodan_data.json port
```

US-börsennotierte Unternehmen

```sh
x shodan entitydb ls
```

In der Netzwerkdatenbank nach Informationen über GOOGL Inc. suchen

```sh
x shodan entitydb search GOOGL
```

Anzahl der Suchen pro Monat mit den Suchkriterien Port 22 abrufen

```sh
x shodan trend search port:22
```

Eine Liste der Facetten zurückgeben, mit denen die Top-Werte einer Eigenschaft aufgeschlüsselt werden können.

```sh
x shodan trend facets
```

Nach Abfragen im Zusammenhang mit 80 suchen

```sh
x shodan query search 80
```

Aktuelle IP-Adresse abrufen

```sh
x shodan ip
```

ping 8.8.8.8

```sh
x shodan ping 8.8.8.8
```
## Einführung



### Über Shodan



Shodan ist eine Suchmaschine, aber sie sucht nicht nach Webseiten, sondern nach Geräten und Systemen, die mit dem Internet verbunden sind (Rechner, Server, Router, Webcams, Ampeln, Smart-Home-Geräte und vieles mehr). Du kannst dir das als das "Google" des Internets der Dinge vorstellen, das sich statt auf Websites auf Geräte konzentriert.



Hier sind einige der wichtigsten Funktionen von Shodan:


- Es macht Angaben zu verbundenen Geräten. Shodan verrät dir den Standort eines Geräts, seine IP-Adresse, das Betriebssystem, offene Ports, die laufenden Dienste und sogar, wer es betreibt.
- Damit lassen sich Sicherheitslücken finden. Hacker können mit Shodan Geräte aufspüren, die fehlerhaft konfiguriert sind oder bekannte Schwachstellen haben, aber Sicherheitsforscher und Unternehmen können es ebenso nutzen, um Schwachstellen in eigenen Systemen zu erkennen und zu beheben.
- Es liefert Einblicke in Trends bei Internetverbindungen. Forscher und Unternehmen können mit Shodan verfolgen, wie verbreitet bestimmte Gerätetypen sind, wo sie stehen und wie sie genutzt werden.



Shodan bietet eine reichhaltige [API](https://developer.shodan.io/api) und [SDKs](https://developer.shodan.io/api/clients) in verschiedenen Sprachen und eignet sich damit ideal für die Weiterentwicklung und Nutzung.



## Offizielle Shodan CLI in Python



Die offizielle Shodan CLI ist in Python implementiert und lässt sich nach den [offiziellen Installationsanweisungen](https://help.shodan.io/command-line-interface/0-installation) per pip installieren.



x-cmd stellt dieses Paket ebenfalls bereit: Mit `x env use shodan` oder `x env try shodan` kannst du einfach die offizielle Python-Version von `shodan` nutzen. x-cmd richtet die benötigte Python-Umgebung automatisch ein und verwaltet sie, du musst Python also nicht selbst installieren.



### Ziele und Vorteile dieses Moduls



Dieses Modul ist eine Shodan CLI, die mit POSIX shell, awk und curl umgesetzt ist. Sie ist leichtgewichtig (keine Sprachlaufzeitumgebungen wie Python oder Node nötig), transparent und leicht erweiterbar.



Wir nutzen das reichhaltige Modul- und Paketökosystem von x-cmd und versuchen aktiv, dieses Modul mit anderen Modulen zu verbinden, um Folgendes zu erreichen:


- Anbindung an Datenquellen wie OSV, CVE, CPE, CWE
- Erzeugung reichhaltigerer und interaktiverer Shodan-Berichte
- Nutzung der Analyse- und Automatisierungsfähigkeiten von LLMs, um Shodan-Daten besser zu verstehen
- Und mehr ...

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan alert](/de/mod/shodan/alert.md) | Alarmverwaltung |
| [x shodan dns](/de/mod/shodan/dns.md) | DNS ansehen |
| [x shodan entitydb](/de/mod/shodan/entitydb.md) | Informationen zu US-börsennotierten Unternehmen abfragen |
| [x shodan geo](/de/mod/shodan/geo.md) | Pings oder DNS-Anfragen von Cloud-Servern in verschiedenen geografischen Regionen senden. |
| [x shodan trend](/de/mod/shodan/trend.md) | Shodan Trends bietet eine monatliche Aufschlüsselung der historischen Shodan-Ergebnisse |
| [x shodan host](/de/mod/shodan/host.md) | View and search domain information |
| [x shodan notifier](/de/mod/shodan/notifier.md) | Benachrichtigungsverwaltung |
| [x shodan httpheader](/de/mod/shodan/httpheader.md) | Informationen über die Anfrage-Header der Shodan-API anzeigen |
| [x shodan info](/de/mod/shodan/info.md) | Informationen zur API-Kreditnutzung des aktuellen Kontos anzeigen |
| [x shodan internetdb](/de/mod/shodan/internetdb.md) | Informationen zu einer bestimmten IP-Adresse in der Netzwerkdatenbank von Shodan nachschlagen |
| [x shodan ip](/de/mod/shodan/ip.md) | Aktuelle IP-Adresse abrufen |
| [x shodan ping](/de/mod/shodan/ping.md) | Zielhost von mehreren geografischen Standorten aus anpingen |
| [x shodan open](/de/mod/shodan/open.md) | Shodans Website in einem Browser öffnen und nach relevanten Informationen suchen |
| [x shodan --](/de/mod/shodan/--.md) | Kurzform für `x shodan host search` |
| [x shodan count](/de/mod/shodan/count.md) | Kurzform für `x shodan host count` |
| [x shodan init](/de/mod/shodan/init.md) | cfg-Konfiguration initialisieren |
| [x shodan profile](/de/mod/shodan/profile.md) | Status des aktuellen Kontos anzeigen |
| [x shodan stream](/de/mod/shodan/stream.md) | TODO |
| [x shodan scan](/de/mod/shodan/scan.md) | Scan-Verwaltung |
| [x shodan cve](/de/mod/shodan/cve.md) | Prüfen, ob an ein bestimmtes Produkt eine Schwachstelle angehängt ist |
| [x shodan cpe](/de/mod/shodan/cpe.md) | Ein CPE 2.3-Wörterbuch basierend auf einem angegebenen Produkt abrufen |
| [x shodan query](/de/mod/shodan/query.md) | Suchabfrage |
| [x shodan ddgo](/de/mod/shodan/ddgo.md) | Mit DuckDuckGo Informationen über Software von der offiziellen shodan-Website suchen |
| [x shodan ddai](/de/mod/shodan/ddai.md) | Inhalt zu shodan-Software mit DuckDuckGo und dem KI-Modul zusammenfassen |
| [x shodan cfg](/de/mod/shodan/cfg.md) | cfg verwenden |
