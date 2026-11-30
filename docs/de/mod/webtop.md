---
url: /de/mod/webtop.md
---
# x webtop

Das webtop-Modul ist eine auf Docker-Befehlen basierende Wrapper-Schicht, die erweiterte Verwaltungsfunktionen für das Image linuxserver/webtop bereitstellt. Sie soll vereinfachen, wie Benutzer mit dem Image linuxserver/webtop interagieren und es verwalten.

linuxserver/webtop ist eine Reihe von Linux-basierten Docker-Images, die von der linuxserver.io-Community erstellt und gepflegt werden und den Benutzern ermöglichen, über einen Browser nahtlos auf die Desktop-Umgebung des Containers zuzugreifen.


::: tip
- Die interaktive Umgebung hat standardmäßig den Alias `alias xwt='x webtop'` gesetzt.
- Der Administrator-Benutzername im webtop-Container lautet "abc"; bei der Verwendung von sudo-Berechtigungen ist standardmäßig kein Passwort erforderlich.
- Standardmäßig erlaubt der Container nur den Zugriff von localhost; andere Hosts können ihn nicht direkt über `http://<IP>:<PORT>` erreichen.
- linuxServer.io/webtop-Dokumentation: https://docs.linuxserver.io/images/docker-webtop/
:::


## Beispiele

Aus einem webtop-Image einen ubuntu-kde-Desktop-Systemcontainer erstellen

```sh
x webtop run ubuntu-kde
```

Aus einem webtop-Image einen arch-xfce-Desktop-Systemcontainer erstellen

```sh
x webtop run arch-xfce
```

Alle webtop-Container auflisten

```sh
x webtop ps
```

Die Desktop-Umgebung des webtop-Containers im Browser öffnen

```sh
x webtop open
```

In den Container x-webtop-40000 einloggen und eine Bash-Sitzung öffnen

```sh
x webtop bash x-webtop-40000
```

Den Container x-webtop-40000 stoppen

```sh
x webtop stop x-webtop-40000
```

HOME-Verzeichniszuordnung des Containers x-webtop-40000 löschen

```sh
x webtop home rm x-webtop-40000
```

Alle webtop-Container gewaltsam entfernen

```sh
x webtop container rmfa
```

Initialisieren Sie die Modulkonfiguration von webtop.

```sh
x webtop init
```
# Einführung in das Webtop-Modul



Das Webtop-Modul vereinfacht die Bereitstellung und Nutzung von Webtop, indem es die Open-Source-Remote-Linux-Desktop-Lösung Kasm mit dem von LinuxServer bereitgestellten Container-Image `linuxserver/webtop` kombiniert.



Dieses Modul ist speziell für chinesische, koreanische und japanische Nutzer optimiert und bietet erweiterte Funktionen für ein besseres Nutzungserlebnis.



## Anwendungsfälle


- Verschiedene Linux-Distributionen und Desktop-Umgebungen bequem lokal ausprobieren.
- Den Browser als wichtigstes Arbeitsmittel in einer containerisierten Desktop-Umgebung nutzen.



## Grenzen



Aufgrund aktueller Kritik möchte ich realistische Erwartungen setzen, damit es nicht zu Missverständnissen kommt.


- Es handelt sich um ein Desktop-System in einem Container, es wird sich daher naturgemäß von einer auf einer virtuellen oder physischen Maschine installierten Linux-Distribution unterscheiden.
- Wegen der Sicherheitseinschränkungen des Containers gegenüber dem Host-System lassen sich snap, flatpak und AppImage nicht verwenden. Über den Paketmanager des Systems kannst du aber trotzdem Desktop-Software installieren. Die Community rund um webtop erprobt zudem proot-app als Lösung, worauf ich später noch eingehe.
- Installierte Software bietet nicht dieselbe ausgereifte Erfahrung wie native Anwendungen auf dem Host. Durch eine höhere Stream-Qualität bis hin zu verlustfrei und die interaktiven Verbesserungen von kasm kommt sie allerdings bemerkenswert nahe.



Angesichts dieser Grenzen ist der Wert von webtop für meinen aktuellen, kommandozeilenzentrierten Arbeitsablauf eingeschränkt, auch wenn jeder Container nur 750MB-1GB RAM belegt und im Leerlauf praktisch keinen CPU- und Stromverbrauch verursacht.



Die webtop-Images bieten jedoch mehrere Vorteile:


- Sie bieten Nutzern, die Container als Entwicklungsumgebung einsetzen, eine Alternative zur Kommandozeile, auch mit Werkzeugen wie den Container-Workspaces von VS Code.
- Sie sind nützlich für Nutzer, die Webseiten dauerhaft geöffnet halten müssen.
- Sie erlauben den Nutzern, einen bestimmten Workflow aus Webseiten und lokalen Anwendungen in einem Container-Desktop zu kapseln und bei Nichtgebrauch einfach zu pausieren.
- Entwickler können Anwendungen direkt im Browser des Container-Desktops über localhost debuggen.



Wenn du weitere interessante Verwendungen entdeckst, teile sie uns gern in den GitHub Discussions, auf Bilibili oder YouTube mit.





## Hauptfunktionen


- **Vereinfachte Bedienung:** Interaktive TUI und Befehlsvervollständigung stellt die x-cmd-Skriptbibliothek bereit, was die Nutzung angenehmer macht.
- **Spracherkennung:** Beim Start des Containers wird automatisch die Sprachkonfiguration anhand der in den Umgebungsvariablen definierten Werte vorgenommen.
- **Mehrere Distributionen und Desktop-Umgebungen:** Probiere verschiedene Linux-Distributionen und Desktop-Umgebungen bequem aus.
- **Browser zuerst:** Optimiert für Nutzungsszenarien, in denen der Browser im containerisierten Desktop das Hauptwerkzeug ist.
- **Abstimmung des Images:** Diese Funktion stellt Skripte bereit, mit denen sich das Basis-Image verändern lässt, wodurch die Startzeit bei jedem weiteren Start sinkt.



## Sicherheit



Standardmäßig erlaubt das Webtop-Modul nur Zugriffe von localhost. Andere Hosts können den Container-Desktop also nicht direkt über `http://<IP>:<PORT>` erreichen. Ein Container-Passwort zu setzen ist deshalb standardmäßig nicht nötig.



**Wenn du den Zugriff für andere Nutzer einschränken musst, verwende bitte die Option `--password {password}`, um ein Passwort zu setzen.**



## Zusätzliche Desktop-Software im Container installieren



Um die Sicherheit des Host-Systems zu schützen, läuft der Webtop-Container mit eingeschränkten Rechten. Anwendungsmanager wie Flathub, Snap und AppImage funktionieren nicht richtig.



Software lässt sich auf folgende Arten installieren:


- **Paketmanager des Systems:** Verwende den eingebauten Paketmanager des Systems, zum Beispiel `apt install flameshot`.
- **proot-apps (experimentell):** Das von LinuxServer bereitgestellte Werkzeug [proot-apps](https://github.com/linuxserver/proot-apps) erlaubt die Installation weiterer Anwendungen. Diese Methode verbraucht allerdings deutlich mehr Speicherplatz. Verbesserungen und umfassendere Unterstützung sind für die Zukunft geplant.





## Wichtige Tipps zur Nutzung von KASM



Zu den obigen Inhalten gibt es passende Demonstrationsbilder; schau dir die Bilder und Videodemos am Anfang dieses Artikels an.



### Bildqualität verbessern



Die Standardeinstellung `stream quality` ist auf `medium` gesetzt. Da webtop jedoch direkt auf dem lokalen Host läuft, spielt die Bandbreite eine geringere Rolle. Es empfiehlt sich, die Qualität auf `extreme` oder sogar `lossless` zu erhöhen.



### Audio aktivieren


- KASM unterstützt eine hochwertige Audio-Synchronisierung.
- Klicke auf die KASM-Einstellungsleiste auf der linken Seite.
- Oben in der Mitte des Bildschirms erscheinen drei Symbole. Das mittlere Symbol aktiviert den Ton, das dritte das Mikrofon.



### (Für chinesische, japanische und koreanische Nutzer) Eingabemethode


- Die beste Konfiguration der Eingabemethode ist oft die der Host-Umgebung.
- Öffne die KASM-Einstellungsleiste auf der linken Seite.
- Suche "IME input mode" und klicke darauf, um es zu aktivieren. Jetzt kannst du die Eingabemethode deiner Host-Umgebung direkt im Remote-Desktop verwenden.



### PWA des Chrome-Browsers nutzen


- KASM unterstützt PWA-Funktionen (Progressive Web App). Diese Funktion bietet ein Nutzungserlebnis, das nativen Desktop-Anwendungen sehr nahtkommt.
- Wenn du die Webseite öffnest, erscheint rechts neben der Adressleiste ein Symbol. Wenn du mit der Maus darüber fährst, erscheint ein Tooltip wie "Install `40000-ubuntu-kde`".
- Klicke darauf, um die PWA-Anwendung zu installieren. Danach kannst du die Anwendungen des Containers direkt mit dieser Anwendung öffnen.
- Unter macOS versucht der aktuelle Befehl `x webtop open` zuerst, die PWA zu öffnen. Schlägt das fehl, greift er auf das Öffnen im Browser zurück. Wir planen, dieses Verhalten schrittweise auch für Linux und Windows zu übernehmen.



### Über Stop hinaus: Pause nutzen


- Wenn manche Container nicht genutzt werden, kannst du sie `stop`pen, um CPU- und Speicherverbrauch zu senken. Beachte, dass nach dem Stoppen offene Webseiten oder Anwendungen im Desktop geschlossen werden.
- Alternativ kannst du sie `pause`n. Beim nächsten `unpause` bleiben deine offenen Webseiten und Anwendungen erhalten.
- Das Pausieren gibt CPU frei, gibt den Speicher des Containers aber möglicherweise nicht ans Betriebssystem zurück. Moderne Linux-Speicherverwaltung wird jedoch immer effizienter, und inaktiver Speicher kann ausgelagert oder komprimiert werden. Du kannst also je nach Szenario und Hardware-Ressourcen zwischen Stoppen und Pausieren wählen.



Persönlich habe ich wegen der häufigen Wechsel zwischen Entwicklungsaufgaben drei webtop-Container zwei Wochen lang im Hintergrund laufen lassen, ohne es zu bemerken. Ich habe in dieser Zeit keine spürbaren Auswirkungen auf CPU, Speicher, Akkulaufzeit oder Wärmeentwicklung festgestellt – wobei es möglich ist, dass ich dafür einfach nicht empfindlich genug bin.



## Für Fortgeschrittene: das HOME-Verzeichnis des Containers verwalten



**Kurzfassung**:



Angenommen, du startest den Container namens `40000-ubuntu-kde`:


- `x webtop rm x-webtop-40000` oder `docker rm x-webtop-40000` entfernt nur den Container selbst. Das HOME-Verzeichnis des Containers (`/config`) bleibt erhalten. Der Grund: Das webtop-Modul legt beim Start ein Verzeichnis auf deinem Host-Rechner an und bindet es im Container an `/config` ein.
- Um auf dieses Verzeichnis zuzugreifen, kannst du die interaktive Option `x webtop home cd` nutzen, die innerhalb von `x webtop ps` verfügbar ist.
- Alternativ erfährst du mehr über die Verwaltung des HOME-Verzeichnisses mit `x webtop home -h`. Wir planen, in Zukunft Funktionen wie Backup und Klonen hinzuzufügen. Bis dahin kannst du dieses Verzeichnis wie jeden anderen Ordner auf deinem System verwalten – sichern, anpassen oder bei Bedarf klonen.



Für ein Backup oder einen Klon des HOME-Verzeichnisses des Containers musst du jetzt verstehen, wie wir Ports, Containernamen und die Daten des HOME-Verzeichnisses abbilden. Mehr dazu weiter unten.



Das Verständnis unseres Designs für die Abbildung von Ports, Containernamen und HOME-Verzeichnis ist nötig, um das HOME-Verzeichnis der Container-Umgebung zu sichern oder zu klonen.



### Konventionen für Ports und Containernamen



Das Webtop-Modul führt eine Konvention ein, bei der jede Kombination aus System und Desktop einen festen Port-Präfix hat:



Beispielsweise:


- `400xx` — ubuntu-kde
- `401xx` — ubuntu-mate
- `410xx` — debian-kde
- `411xx` — debian-mate



Angenommen, ein Nutzer startet maximal 10 lokale Container-Desktops gleichzeitig:


- Der erste ubuntu-kde-Container exportiert den kasm-Port als `40000`, der zweite nutzt `40010` und so weiter.
- Die erste debian-mate-Instanz exportiert den kasm-Port als `41100`, die zweite nutzt `41110` und so weiter.



Wir haben neun Ports für die Abbildung auf jeden Container reserviert.



**Container heißen `x-webtop-<PORT>`**, während der Standardname für den Web-Tab oder die PWA `<PORT>-<OS>-<DESKTOP>` lautet.



Ein Container namens `x-webtop-40000` hätte also einen Tab mit dem Namen `40000-ubuntu-kde`.



Da Nutzer in der Regel bei einer Kombination aus OS und Desktop bleiben, memorisieren sie das Muster nach ein paar Verwendungen schnell. Zwar geht dabei etwas Flexibilität verloren, aber es entfällt das lästige Benennen bei jedem Mal. Wir überlegen uns, wie wir später eigene Labels einbauen können.





### Design der Persistenz des HOME-Verzeichnisses


- **Standardabbildung:** Das HOME-Verzeichnis des Containers (`$HOME`) wird automatisch auf `/config` im Dateisystem des Hosts abgebildet.
- **Einheitliche UID und GID:** Die UID und GID des Container-Nutzers bleiben mit dem Host konsistent, damit die Dateiberechtigungen stimmen.



**Kein Datenverlust im HOME-Verzeichnis beim Neustart**



Sofern die HOME-Daten des Hosts nicht ausdrücklich gelöscht werden, wird bei jedem Neustart des Containers – solange der Containername gleich bleibt – die vorherigen HOME-Daten automatisch auf den neuen Container abgebildet. Damit bleiben Einstellungen erhalten wie:


- Desktop-Konfigurationen (etwa Hintergrundbild und Themes)
- Installierte x-cmd- und proot-apps-Software



### Konflikte und Verwechslungen vermeiden



Dieselbe Reihe von System- und Desktop-Kombinationen verwendet dieselbe Reihe von Ports und Containernamen. So wird verhindert, dass die Konfigurationsdaten verschiedener Systeme und Desktops in einem einzigen HOME-Verzeichnis vermischt werden.



### proot-apps-Software



proot-apps ist ein containerisierter Desktop-Softwaremanager von LinuxServer.



Ähnlich wie x-cmd wird Software im Benutzerbereich installiert, sodass Privilegien und Änderungen an globalen Abhängigkeiten entfallen. Die Software bleibt erhalten, wenn dasselbe HOME-Verzeichnis erneut geladen wird. Der zentrale Nachteil ist der erhebliche Speicherplatzbedarf der Software, der auf der zugrunde liegenden proot-Technologie beruht.



Wir arbeiten aktiv an verwandten Technologien und planen, künftig umfassendere Unterstützung anzubieten.



## Weitere Themen



### Zentrale UX-Bedenken bei Remote-Desktops



Damit eine containerisierte Desktop-Lösung wirklich brauchbar ist, muss sie zwei zentrale Herausforderungen meistern, und kasm löst beide ausgezeichnet:


1. Unterstützung für chinesische Eingabemethoden – Die Nutzung der lokalen Eingabemethode ist entscheidend.
2. Videowiedergabe
3. Audiowiedergabe



Problem 1: Ich habe die Notwendigkeit, dies in den Einstellungen zu aktivieren, während der Feiertage zum 1. Oktober entdeckt.



Problem 3: Innerhalb der kasm-Version habe ich keine Lösung gefunden, während sich Audio im webtop-Image ganz einfach aktivieren lässt.





### Gründe, warum wir das kasm-Image nicht verwenden:


- Die Entwicklungsstrategie hat das kasm-Modul in den Vordergrund gestellt, webtop entstand erst danach.
- Das kasm-Image setzt eine Serverumgebung voraus und verlangt daher standardmäßig eine Zertifikatskonfiguration, HTTPS und ein Passwort. x-cmd ist dagegen auf die lokale Ausführung zum Testen, für Sandboxen und in der Entwicklung ausgerichtet.
- Das webtop-Image passt besser zu diesem lokalen Nutzungsmodell. Zudem geht der Autor von webtop die Herausforderungen bei der Installation von Desktop-Software (in beiden Projekten vorhanden) mit proot-apps an.
- Das kasm-Modul ist derzeit nicht im öffentlichen x-cmd-Release enthalten. Die weiteren Entwicklungs- und Release-Pläne für kasm werden einen anderen Schwerpunkt haben.



## Zukünftige Pläne


- Automatische Installation der lokalen x-cmd-Version beim Start des Containers.
- Hinzufügen der Unterbefehle `clone` und `backup`.
- Funktion zum sicheren Teilen des lokalen Desktops.
- Weitere Anpassungsoptionen.
- Optimierung des Speicherplatzverbrauchs von proot-apps.
- Unterstützung beim Erzeugen von Docker-Compose-Dateien.
- Mögliche Umsetzung einer Webtop-Server-Lösung.



Diese Version erklärt die Funktionen, die Sicherheitsrichtlinien, die Installationsmöglichkeiten und die Zukunftspläne des Webtop-Moduls klarer und enthält praktische Hinweise, die sich an der Nutzungserfahrung orientieren.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x webtop --init](/de/mod/webtop/--init.md) | Konfiguration über ein interaktives Formular initialisieren |
| [x webtop --cfg](/de/mod/webtop/--cfg.md) | Konfigurationsverwaltung |
| [x webtop --cur](/de/mod/webtop/--cur.md) | Die webtop-Konfiguration, die die aktuelle Sitzung verwaltet |
| [x webtop ls](/de/mod/webtop/ls.md) | Die in webtop verfügbaren Images auflisten |
| [x webtop open](/de/mod/webtop/open.md) | Öffnen Sie die Desktop-Umgebung des webtop-Containers im Browser oder besuchen Sie die zugehörige Ressourcen-Website |
| [x webtop home](/de/mod/webtop/home.md) | Verwaltung der HOME-Verzeichniszuordnung für den webtop-Container |
| [x webtop image](/de/mod/webtop/image.md) | Verwaltung des webtop-Images |
| [x webtop container](/de/mod/webtop/container.md) | Webtop-Container verwalten |
| [x webtop run](/de/mod/webtop/run.md) | Einen neuen Container aus einem webtop-Image erstellen und ausführen |
| [x webtop ps](/de/mod/webtop/ps.md) | Alle webtop-Container auflisten |
| [x webtop stop](/de/mod/webtop/stop.md) | Den webtop-Container stoppen |
| [x webtop restart](/de/mod/webtop/restart.md) | Den Webtop-Container neu starten. |
| [x webtop start](/de/mod/webtop/start.md) | Den gestoppten Webtop-Container starten. |
| [x webtop rm](/de/mod/webtop/rm.md) | Den webtop-Container entfernen |
| [x webtop pause](/de/mod/webtop/pause.md) | Alle Prozesse im webtop-Container anhalten |
| [x webtop unpause](/de/mod/webtop/unpause.md) | Die Prozesse im webtop-Container fortsetzen |
| [x webtop bash](/de/mod/webtop/bash.md) | In den webtop-Container einloggen und eine Bash-Sitzung öffnen |
| [x webtop all](/de/mod/webtop/all.md) | Alle webtop-Container mit einem Klick verwalten |
