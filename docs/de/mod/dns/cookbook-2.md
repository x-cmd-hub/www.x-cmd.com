---
url: /de/mod/dns/cookbook-2.md
---

# Langsame Seiten? Setze diese "verschmähte IP" als dein DNS und sieh zu, wie der First Paint fliegt

Du klickst auf einen Link, der Browser kreiselt drei Sekunden lang, dann kommt für zwei weitere Sekunden eine leere Seite, und der Inhalt tröpfelt nach. Mein erster Gedanke war, das WLAN spinnt, also habe ich den Router neu gestartet. Mein zweiter Gedanke war, dass mein Internet-Tarif nicht reicht, und ich stand kurz davor, ein Upgrade zu buchen. Dann habe ich im Terminal einen kurzen Befehl ausgeführt und begriff, dass das Problem keines davon war: Der DNS meines Rechners war – vom Kauf tag an – immer der Standardserver, den mein Provider mir hingeschoben hatte.

**Der Standard-DNS deines Providers ist nicht darauf ausgelegt, schnell zu sein. Er ist darauf ausgelegt, "aufzulösen, mehr nicht".**

## Die von der ganzen Welt verschmähte IP wurde zum Netzwerk-Beschleuniger

Bei der Recherche dazu ist mir etwas ziemlich Interessantes aufgefallen.

1.1.1.1 – vier Einsen, die einprägsamste Adresse im Internet. Doch genau weil sie so einprägsam ist, haben sich unzählige Gerätehersteller und Tutorial-Autoren bei ihren Dokumentationen für sie als Platzhalter entschieden. Jahrzehntelang ist eine Unmenge an Streifverkehr aus der ganzen Welt auf diese IP geprallt. Am 1. April 2018 hat Cloudflare angekündigt, diesen "heißten Kartoffel" in einen öffentlichen DNS zu verwandeln – mit dem Versprechen, niemals IPs zu protokollieren und niemals Daten zu verkaufen.

**Was mich an dieser Geschichte wirklich beeindruckt hat, war nicht, wie klug Cloudflare war – sondern die Erkenntnis, dass der DNS, den ich seit Jahren benutzt habe, weit langsamer sein könnte als 1.1.1.1.**

## Die Zeit, die dir der DNS deines Providers stiehlt

Als ich mir genauer anschaue, wie DNS tatsächlich funktioniert, wird mir klar: Das Problem ist schlimmer als gedacht.

Eine DNS-Abfrage ist der erste Schritt jedes Web-Requests. Bevor irgendetwas geladen wird, muss der Browser den Domainnamen in eine IP-Adresse übersetzen – dauert dieser Schritt 200 Millisekunden länger, sind dein schneller Breitbandanschluss und dein teurer Router völlig egal. Und die Latenz des Standard-DNS deines Providers liegt oft um das 5- bis 10-Fache höher als bei öffentlichen DNS-Angeboten.

Es ist aber nicht nur langsam. Es gibt sogar unangenehmere Probleme:

* **Zu Werbeseiten umgeleitet**: Der DNS deines Providers leitet Domains, die es nicht gibt, manchmal "hilfsbereit" auf die eigene Suchseite um. Wenn ich früher diese Pop-up-Werbung gesehen habe, war mein erster Gedanke immer "diese Seite ist voller Werbung" – nie ist mir in den Sinn gekommen, dass das Problem am DNS lag.
* **DNS geändert und trotzdem passiert nichts**: Einmal habe ich einem Online-Tutorial folgend meinen DNS geändert, aber als ich danach eine Webseite öffnete, änderte sich gar nichts. Ich hielt das Ganze für nutzlos und habe ihn leise zurückgesetzt. Später habe ich erfahren, dass es nicht nutzlos war – mein lokaler DNS-Cache lieferte weiterhin die alten Ergebnisse. Mir fehlte ein Schritt.

## Von "durch die Systemeinstellungen graben" zu "einem Befehl"

Wie abschreckend ist es, den DNS von Hand zu ändern? Unter macOS lautet der Pfad: Systemeinstellungen → Netzwerk → WLAN → Details → DNS → auf das Pluszeichen klicken → IP eintippen → auf OK klicken → auf Apply klicken. Sieben Schritte. Windows ist noch schlimmer. Und damit bist du noch nicht durch – du musst zusätzlich noch nach "DNS-Cache leeren" suchen.

Deshalb habe ich `x dns` gebaut, das all das in vier Befehle presst:

* **Sehen, was du hast**: `x dns current` – erfahre auf einen Blick, welchen DNS-Server du verwendest.
* **Optionen vergleichen**: `x dns ls` – listet Alibaba, Cloudflare, Google, DNSPod und weitere auf, jeweils mit der lokal gemessenen Latenz versehen.
* **Umschalten per Klick**: `x dns set` – wähle die Option mit der niedrigsten Latenz und drücke die Eingabetaste. Derselbe Befehl funktioniert unter macOS, Linux und Windows.
* **Sofort wirksam**: `x dns refresh` – leert deinen lokalen DNS-Cache. Deshalb hat meine frühere DNS-Änderung scheinbar nichts bewirkt – ich hatte nur die Einstellung geändert, ohne den Cache zu leeren.

---

Die erste Meile deiner Internetgeschwindigkeit sollte nicht von einem DNS-Server deines Providers gebremst werden, von dem du noch nie gehört hast. Das Umschalten des DNS ist eine von diesen Aufgaben "weiß ich, dass ich sollte, aber schiebe es immer auf" – lass vier Befehle damit Schluss machen. Öffne dein Terminal, führe `x dns current` aus – ich wette, sobald du das Ergebnis siehst, willst du wechseln.
