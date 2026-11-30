---
url: /de/mod/plwr/cookbook-1.md
---

# Wie man eine Webseite als Bild aufnimmt

Ich musste vor Kurzem ein paar interessante Websites in sozialen Medien teilen. Manche Sites erkennen externe Links nicht richtig. Ein Bild lässt die wichtigen Stellen außerdem schnell sehen und eignet sich als Notiz. Dafür brauchte ich einen einfachen Weg, eine Webseite als Bild zu exportieren und zu teilen.

Unten drei Situationen und jeweils ein passender Weg, eine Webseite in ein Bild zu verwandeln.

## x-cmd auf der Kommandozeile: `x plwr shot`

Das basiert auf Playwright.

## Der einfachste Weg -- eine Browser-Erweiterung

Wenn du nichts stapelweise verarbeiten musst, ist eine Browser-Erweiterung die einfachste Lösung.

Ich benutze derzeit GoFullPage.

Eine Browser-Erweiterung kann außerdem deine Browser-Einstellungen übernehmen (zum Beispiel einen Proxy). `x plwr shot` nutzt dagegen nicht deine aktuelle Browser-Konfiguration.

Sieh dir vor jeder Browser-Erweiterung genau an, welche Rechte sie verlangt.

## Andere Online-Konverter

Die folgenden Seiten haben Werbung. Achte auch auf deine Privatsphäre.

- [freeconvert](https://www.freeconvert.com/webpage-to-jpg): erweiterte Parametereinstellungen
- [i2img](https://www.i2img.com/url-to-image): unterstützt 800px, 1280px und 1440px; jpeg, png und webp sind wählbar

Oder such selbst:

- Mit DuckDuckGo [nach webpage to picture suchen](https://duckduckgo.com/?q=webpage+to+picture)
- Mit Bing [nach webpage to picture suchen](https://www.bing.com/search?q=webpage+to+picture)

## Weitere Lösungen, die ich nicht übernommen habe

Dass ich sie nicht übernommen habe, heißt nicht, dass sie nicht funktionieren oder schlecht sind. Ich habe sie nur noch nicht ausprobiert und die Projektqualität nicht weiter angeschaut.

Ich meine, so eine Lösung muss HTML wirklich darstellen. Dafür braucht es ein gängiges, weit verbreitetes Browser-Framework. Ältere oder wenig verbreitete Ansätze haben in den Details Probleme.

Deshalb bin ich nicht bei CutyCapt geblieben, das auf Qt WebKit basiert.

https://superuser.com/questions/280552/how-can-i-render-a-website-as-an-image-from-the-shell
