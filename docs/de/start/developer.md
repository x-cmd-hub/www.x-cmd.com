---
url: /de/start/developer.md
---

# Einführung für Entwickler

Als Script-Enthusiast lässt sich das Ziel von x-cmd in einem Satz zusammenfassen:

> Wie die Skripte, die wir schreiben, schnell in verschiedenen Umgebungen bereitgestellt und ausgeführt werden können.

## Zu lösende Probleme

::::ol
:::li Script herunterladen
:::

:::li Laufzeitabhängigkeiten installieren
Laufzeitumgebung der Skriptsprache bei Bedarf herunterladen, Installation der Abhängigkeitsbibliotheken auslösen, Ausführung auslösen
:::
::::

Wenn du mit TypeScript/Node.js oder Golang weitermachst, wäre das ziemlich einfach. Tatsächlich wurde die allererste Version in TypeScript geschrieben und bildete eine Funktionalität ähnlich wie npx ab. Später wurde sie wegen der Startzeit-Effizienz in Go neu geschrieben. Bis vor drei Jahren haben wir angefangen, mögliche Lösungen in bash und posix-shell zu erkunden. Nach drei Jahren Erkundung nahm x-cmd endlich Gestalt an.

## Was x-cmd heute im Wesentlichen kann, kann auch asdf

::::ul
:::li Funktionsumfang
Funktionalität von asdf (asdf = nvm + pyenv + sdkman + verschiedene Sprachumgebungs-Manager)
:::

:::li Technische Unterschiede
asdf ist in bash geschrieben, x-cmd nutzt die kompatiblere posix-shell und awk. Als Neuzugang hat x-cmd einen deutlich geringeren Lade- und Startzeit-Overhead
:::

:::li Anzahl der Pakete
Die installierbaren Werkzeuge von asdf (800+) sind etwas mehr als die von x-cmd (500+). Um Download-Quellen stabil und sicher zu halten, packt x-cmd die meisten Werkzeuge selbst neu und gibt sie heraus — das ist eine Menge Arbeit
:::

:::li Ergänzende Ökosysteme
x-cmd bietet ein asdf-Modul; asdf-Nutzer können über das asdf-Modul direkt auf das riesige Ökosystem von asdf zugreifen. asdf hängt von git ab; x-cmd kann git automatisch in der lokalen Benutzerumgebung herunterladen und installieren, wenn eine globale git-Installation nicht praktisch ist — nach dem Prinzip der geringsten Eingriffe
:::
::::

## Git-Erweiterungen

::::ul
:::li git-Modul
Erweitert häufige Befehle im git-Bereich — etwa das dauerhafte Löschen einer Datei aus einem Repository
:::

:::li gitconfig-Modul
Bietet deklarative Konfigurationsfunktionen für Projekte
:::

:::li githook
Bietet eine Funktionalität ähnlich wie husky
:::

:::li CLI-Werkzeuge
Leichtgewichtige, aber hoch interaktive CLIs für gängige git-Dienste wie [gh](/de/mod/gh.md), [gt](/de/mod/gt.md) und andere, in sh/awk implementiert
:::
::::

## AI/LLM

(Wird ergänzt)

## Erweiterungen für unterschiedliche Entwicklungsumgebungen

(Wird ergänzt)

## Schneller Zugriff auf die CLI-Werkzeuge von Cloud-Diensten

(Wird ergänzt)
