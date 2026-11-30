---
url: /de/mod/tping/cookbook-2.md
---

# Cloud-Server antwortet nicht auf ping? Schuld ist der „Kamera-Aufstand“ von 2016

Du startest einen Cloud-Server, SSH läuft, Nginx liefert fröhlich Traffic – und aus Gewohnheit schießt du ein ping ab: nichts. Erster Reflex: Die Maschine ist kaputt? Du eröffnest ein Ticket, grabst dich in die Security Group, stochst an der Firewall herum – und nachdem du den ganzen Stack durchquert hast, erkennst du endlich: **Cloud-Anbieter blockieren ICMP standardmäßig. Dein ping hätte niemals durchgehen können.**

In der Default-Sicherheitsrichtlinie fast jedes Cloud-Anbieters ist eingehender ICMP abgeschaltet. Der Grund führt zurück auf eine einzige internetweite Katastrophe, ausgelöst von Webcams.

## Der Tag, an dem Kameras das Internet mitnahmen

Im Oktober 2016 wurde Dyn – ein großer DNS-Anbieter aus den USA – von einem rekordverletzenden DDoS-Angriff getroffen, der Twitter, GitHub, Reddit, Netflix und eine lange Liste weiterer Anbieter lahmlegte. Die Angriffsquelle war kein Botnetz aus Servern. Es waren zig Millionen internetverbundene Kameras rund um den Globus, infiziert mit einer Malware namens Mirai, die sich kollektiv „auflehnten“ und eine Flutwelle aus ICMP- und UDP-Traffic auf Dyn schickte, die den DNS-Dienst restlos ertränkte.

In den Folgejahren trafen AWS, Alibaba Cloud und Tencent Cloud dieselbe Entscheidung: **„eingehendes ICMP blockieren“ fest in die Default-Sicherheitsrichtlinie schreiben.**

## ICMP-Erreichbarkeit ≠ Dienst-Erreichbarkeit

`ping` reist über ICMP. Wenn der Cloud-Anbieter eingehenden ICMP blockiert, wird jeder ping verworfen – nicht weil dein Server down ist, sondern weil das Protokoll der Sonde selbst abgefangen wurde.

Aber selbst wenn ICMP nicht blockiert wäre, ist `ping` kein verlässliches Werkzeug, um einen Dienstserver zu prüfen. ICMP hat im Netzwerk-Stack die niedrigste Priorität – Router werfen ihn bei Überlast als Erstes weg. Anders gesagt: Ein fehlgeschlagener ping bedeutet nicht, dass dein Dienst down ist, und ein erfolgreicher ping beweist nur, dass die Netzwerkschicht erreichbar ist. Über die Dienstschicht sagt er nichts.

Es gibt nur ein verlässliches Kriterium: **lässt sich tatsächlich eine TCP-Verbindung aufbauen?** Probier einen Handshake gegen 22 (SSH), 80 (HTTP), 443 (HTTPS), 3306 (MySQL). Erst wenn diese Handshakes sauber durchlaufen, kannst du sicher sein, dass der Port lauscht und der Dienst antwortet.

Genau das macht `x tping`. Es nutzt TCP, um den Zielport zu handshaken, und misst die Handshake-Latenz des tatsächlichen Dienstports – ohne nmap-Installation, ganz ohne Wireshark.

## Den echten Zustand des Servers über TCP lesen

* **Liveness-Check für einen neuen Server**: Du hast gerade eine Cloud-Instanz gekauft, SSH läuft, aber ping nicht – das beunruhigt dich. Führe `x tping --bar my-server.com:22` aus, und das Balkendiagramm zeigt dir in Echtzeit die Handshake-Latenz des SSH-Ports. Wenn die grünen Balken pulsieren, weißt du: *die Maschine lebt, ICMP ist nur blockiert.*
* **Latenzvergleich zwischen mehreren Knoten**: Dein Dienst läuft in Tokio und Frankfurt. Welcher ist näher? Führe `x tping --bar node-tokyo.com:443` gegen `x tping --bar node-frankfurt.com:443` aus, stelle die Balkendiagramme nebeneinander, und der schnellere Knoten springt sofort ins Auge.
* **Beobachtung der langfristigen Stabilität**: Du vermutest, dass ein Port sporadisch in einen Timeout läuft, und willst die Latenzverteilung über ein Zeitfenster festhalten. Führe `x tping --heatmap my-server.com:443` aus – die Heatmap legt die Latenzschwankung offen und zeigt genau, welche Sekunden gezittert haben und wie lange.

---
Cloud-Anbieter, die ICMP blockieren, sind ein Fakt. Aber du verlierst dadurch nicht die Fähigkeit, Netzwerke zu prüfen. Wenn ping das nächste Mal fehlschlägt, geh nicht direkt davon aus, dass „der Server tot ist“ – probier `x tping <host>:<port>` und taste den echten Dienstport über TCP ab.
