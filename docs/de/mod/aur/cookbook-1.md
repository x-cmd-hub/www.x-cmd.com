---
url: /de/mod/aur/cookbook-1.md
---

# x aur - Dein AUR-Assistent für Arch Linux

Arch Linux ist für seine „Rolling Release“- und „Nutzer-beigesteuerte“-Designphilosophie bekannt, und AUR (Arch User Repository) ist das Herzstück dieser Philosophie. AUR beherbergt eine riesige Sammlung von community-gelisteten Paketen, mit der du Anwendungen erreichst, die es in den offiziellen Repositories nicht gibt. AUR-Pakete im Terminal zu suchen und zu durchsuchen erfordert allerdings normalerweise manuelle Abfragen und das Kopieren von Paketnamen – ein mühsamer Vorgang.

`x aur` ist genau dafür gemacht, diesen Pain Point zu lösen. Es bietet Arch-Linux-Nutzern eine flüssige interaktive Oberfläche und verbindet sie mit `fzf`, um Pakete intuitiv zu filtern und auszuwählen. Dazu kommen Funktionen wie die Anzeige beliebter Paket-Ranglisten, mit denen du schnell hochwertige und gefragte Anwendungen entdeckst.

## Schnellstart: Interaktive AUR-Paketsuche

Der häufigste und intuitivste Weg, `x aur` zu nutzen, ist der direkte Aufruf des Befehls – er startet eine interaktive Oberfläche für die unscharfe Paketsuche.

```sh
# Interaktive Suchoberfläche starten
x aur
```

<!-- ![aur_app](/de/image/mod/aur.1.webp) -->

Dieser Befehl startet die interaktive fzf-Oberfläche: links siehst du die Paketliste, rechts die Vorschauinformationen. Du kannst mit Stichwörtern unscharf suchen, mit den Pfeiltasten auf und ab ein Paket auswählen und mit Enter die Auswahl bestätigen.

## Paketdetails ansehen

Wenn du den Paketnamen schon kennst, nutze den Unterbefehl `info`, um die Details zu sehen:

```sh
# Details zu x-cmd anzeigen
x aur info x-cmd
```

<!-- ![aur_info](/de/image/mod/aur.2.webp) -->

Dieser Befehl zeigt die vollständigen Paketinformationen an: Paketname, Version, Beschreibung, Maintainer, Anzahl der Stimmen, Popularitätswert, Datum der letzten Aktualisierung und weitere wichtige Daten. So kannst du entscheiden, ob sich die Installation eines Pakets lohnt.

## Paketlisten durchstöbern

Der Unterbefehl `ls` listet die Pakete im AUR auf – praktisch, um sie gesammelt anzusehen oder weiterzuverarbeiten:

```sh
# Im TSV-Format exportieren, leicht für Skripte zu verarbeiten
x aur ls --tsv
```

<!-- ![aur_ls](/de/image/mod/aur.3.webp) -->

Die Ausgabe im TSV-Format eignet sich besonders gut für Datenanalysen oder die Anbindung an andere Werkzeuge – du kannst die Ergebnisse leicht in Tabellenkalkulationsprogramme importieren oder weiterverarbeiten.

## Beliebte Pakete entdecken

Du willst die beliebtesten Anwendungen im AUR finden? Nutze den Unterbefehl `top`, um die Rangliste der beliebten Pakete zu sehen:

```sh
# Die 1000 beliebtesten Pakete ansehen (Standard)
x aur top

# Top 200 ansehen
x aur top 200
```

<!-- ![aur_top](/de/image/mod/aur.4.webp) -->

Diese Funktion ist besonders nützlich, um hochwertige Anwendungen zu entdecken – anhand der Stimmen und der Popularität findest du schnell empfohlene Spitzenpakete aus der Community.

## Lokale AUR-Datenbank aktualisieren

Damit die Suchergebnisse den aktuellen Stand des AUR wiedergeben, kannst du die lokale Datenbank manuell aktualisieren:

```sh
# AUR-Paketliste aktualisieren
x aur update
```

Beim ersten Nutzen der Suchfunktion von `x aur` aktualisiert das System die Datenbank automatisch. Danach greift der Befehl auf den lokalen Cache zurück. Führe diesen Befehl aus, wenn du die aktuellen Paketinformationen manuell nachladen willst.

## Weitere Informationen

Mehr Informationen findest du auf unserer Homepage: https://x-cmd.com/mod/aur
