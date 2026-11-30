---
url: /de/mod/bwh.md
---
# x bwh

Verwalten Sie Ihre BandwagonHost VPS-Server über die Befehlszeile.
## Einführung



Das bwh-Modul ist ein BandwagonHost-CLI-Modul, das vom x-cmd-Team auf Basis der BandwagonHost-API mit Shell und AWK gekapselt wurde. Es soll VPS-Server auf der BandwagonHost-Plattform leicht und effizient verwalten.



## Hauptfunktionen


- Als eines der Module von x-cmd bietet das bwh-Modul eine sofort einsatzbereite, vollständige Funktionalität sowie eine freundliche Kommandozeilen-Vervollständigung.
- Das bwh-Modul folgt beim Kommandoaufbau der Designphilosophie der x-cmd-CLI und bleibt damit konsistent zu den anderen x-cmd-CLIs.
- Aufbauend auf dem TUI-System von x-cmd bietet es eine einheitliche und benutzerfreundliche Kommandozeilen-Interaktion.
- Das Modul filtert und verknüpft die zurückgegebenen Informationen und stellt sie in einer besser lesbaren Form dar, was die Nutzung angenehmer macht.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x bwh current](/de/mod/bwh/current.md) | Anzeigen oder Ändern der aktuellen VPS-Konfiguration. |
| [x bwh --cfg](/de/mod/bwh/--cfg.md) | Verwalten Sie die Konfigurationsdatei. |
| [x bwh sshkey](/de/mod/bwh/sshkey.md) | Verwalten Sie die SSH-Schlüssel Ihrer VPS. |
| [x bwh iso](/de/mod/bwh/iso.md) | Verwalten Sie die ISO-Abbilder Ihrer VPS. |
| [x bwh privateip](/de/mod/bwh/privateip.md) | Verwalten Sie die privaten IP-Adressen Ihrer VPS. |
| [x bwh info](/de/mod/bwh/info.md) | Anzeigen detaillierter Informationen über Ihre VPS. |
| [x bwh start](/de/mod/bwh/start.md) | Startet die VPS. |
| [x bwh stop](/de/mod/bwh/stop.md) | Stoppt die VPS. |
| [x bwh restart](/de/mod/bwh/restart.md) | Startet die VPS neu. |
| [x bwh kill](/de/mod/bwh/kill.md) | Erzwingt das Stoppen einer nicht reagierenden VPS.  Mit Vorsicht verwenden! |
| [x bwh unsuspend](/de/mod/bwh/unsuspend.md) | Hebt den Suspend-Status einer VPS auf, die wegen eines Verstoßes gegen die Richtlinie ausgesetzt wurde. Erfordert die `record_id`. |
| [x bwh clonefromexternalserver](/de/mod/bwh/clonefromexternalserver.md) | Klonen Sie einen Server aus einer externen Quelle. |
| [x bwh sethostname](/de/mod/bwh/sethostname.md) | Setzen Sie einen neuen Hostnamen für Ihre VPS. |
| [x bwh setptr](/de/mod/bwh/setptr.md) | Setzen Sie einen neuen PTR-Eintrag (Reverse-DNS) für die IP-Adresse Ihrer VPS. |
| [x bwh resetrootpassword](/de/mod/bwh/resetrootpassword.md) | Erzeugen Sie ein neues root-Passwort für Ihre VPS und legen Sie es fest. |
| [x bwh reinstall](/de/mod/bwh/reinstall.md) | Installieren Sie das Betriebssystem auf Ihrer VPS neu. |
| [x bwh sh](/de/mod/bwh/sh.md) | Führen Sie Shell-Befehle oder -Skripte auf Ihrer VPS aus. |
| [x bwh snapshot](/de/mod/bwh/snapshot.md) | Verwalten Sie Snapshots Ihrer VPS. |
| [x bwh backup](/de/mod/bwh/backup.md) | Verwalten Sie Backups Ihrer VPS. |
| [x bwh migrate](/de/mod/bwh/migrate.md) | Migrieren Sie Ihre VPS an einen anderen Standort. |
| [x bwh policyviolation](/de/mod/bwh/policyviolation.md) | Verwalten Sie Richtlinienverstöße. |
