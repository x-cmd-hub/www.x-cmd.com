---
url: /de/mod/claw/service.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> service

Den x-claw-Hintergrunddienst verwalten


::: tip Serviceoperationen können auch direkt über x claw start/stop/restart/status/log aufgerufen werden.
Mit install/uninstall werden Startdiensteinträge registriert oder entfernt.
:::


## Beispiele

Beispiel: Den claw-Hintergrunddienst starten

```sh
x claw service start
```

Beispiel: claw als Startdienst registrieren

```sh
x claw service install
```

Beispiel: claw aus den Startdiensten entfernen

```sh
x claw service uninstall
```

Beispiel: Status des claw-Dienstes prüfen

```sh
x claw service status
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claw service start](#x-claw-service-start) | Den x-claw-Hintergrunddienst starten |
| [x claw service stop](#x-claw-service-stop) | Den x-claw-Hintergrunddienst stoppen |
| [x claw service restart](#x-claw-service-restart) | Den x-claw-Hintergrunddienst neu starten |
| [x claw service status](#x-claw-service-status) | Status des x-claw-Dienstes anzeigen |
| [x claw service log](#x-claw-service-log) | Protokolle des x-claw-Dienstes anzeigen |
| [x claw service install](#x-claw-service-install) | x claw als Startdienst registrieren |
| [x claw service uninstall](#x-claw-service-uninstall) | x claw aus den Startdiensten entfernen |


### x claw service start

Den x-claw-Hintergrunddienst starten



::: tip Startet nur den x-claw-service-Daemon; es wird keine IM-Plattform automatisch verbunden.
Nach dem Start verbinden Sie eine Plattform mit `x claw connect <im>`, z. B.:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    Wenn aktive IM-Chats vorhanden sind, hält der Dienst-Heartbeat sie am Leben.



    Andernfalls wird eine empfohlene, bereite Plattform protokolliert.
:::


- **Beispiele**:

Szenario: Den Hintergrunddienst claw starten

```sh
x claw start
```

Szenario: WeChat nach dem Start des Dienstes manuell verbinden

```sh
x claw connect weixin
```

Szenario: Alle Feishu-Gruppen nach dem Start des Dienstes manuell verbinden

```sh
x claw connect feishu:groups
```

- **Verwendung**:

```sh
x claw service start
```

### x claw service stop

Den x-claw-Hintergrunddienst stoppen



::: tip
Stoppen Sie den X-Claw-Hintergrunddienst und den Heartbeat-Worker. Zum Trennen der IM-Plattformen verwenden Sie `x claw disconnect`.
:::


- **Beispiele**:

Szenario: Den claw-Hintergrunddienst und den Heartbeat-Worker vollständig stoppen

```sh
x claw stop
```

- **Verwendung**:

```sh
x claw service stop
```

### x claw service restart

Den x-claw-Hintergrunddienst neu starten



::: tip Starten Sie den x-claw-service-Daemon neu und stellen Sie alle aktiven IM-Verbindungen wieder her.
Ist kein IM-Chat aktiv, wird automatisch keine Plattform verbunden.

Verwenden Sie `x claw connect <im>` / `x claw disconnect <im>` zur Verwaltung der Verbindungen.
:::


- **Beispiele**:

Szenario: Dienst neu starten und aktive IM-Verbindungen wiederherstellen

```sh
x claw restart
```

Szenario: Gateway nach Konfigurationsänderungen neu starten

```sh
x claw restart
```

- **Verwendung**:

```sh
x claw service restart
```

### x claw service status

Status des x-claw-Dienstes anzeigen



::: tip Standardmäßig wird ein benutzerfreundliches Blockformat mit Overview / Heartbeat / IM Connections / Cron Jobs ausgegeben.
Verwenden Sie `x claw status --yaml` für eine maschinenlesbare Ausgabe.
:::


- **Beispiele**:

Szenario: Schnell prüfen, ob das Gateway läuft, sowie IM-Verbindungen und Agentenstatus ansehen

```sh
x claw status
```

Szenario: YAML zur Auswertung durch Skripte ausgeben

```sh
x claw status --yaml
```

- **Verwendung**:

```sh
x claw service status [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yaml` | Maschinenlesbares YAML ausgeben (entspricht dem bisherigen Verhalten von x claw status) |


### x claw service log

Protokolle des x-claw-Dienstes anzeigen



::: tip Die Protokolle enthalten die Nachrichtenverarbeitung und Heartbeat-Aufzeichnungen aller IM-Plattformen.
Standardmäßig werden die letzten 50 Protokolleinträge angezeigt, danach folgt die Protokollausgabe in Echtzeit.

Mehrzeilige Einträge werden unterstützt (z. B. Agent-Ausgabe).

`D|claw:`-Debug-Protokolle sind standardmäßig ausgeblendet; mit --debug werden sie angezeigt.

Heartbeat-Protokolle sind mit [HB] gekennzeichnet, um sie leicht zu erkennen.
:::


- **Beispiele**:

Szenario: Die letzten 50 Log-Einträge in Echtzeit ansehen, um aktuelle Probleme bei der Nachrichtenverarbeitung oder dem Heartbeat zu diagnostizieren

```sh
x claw log
```

Szenario: Protokolle der letzten 30 Minuten ansehen

```sh
x claw log --since 30m
```

Szenario: Die letzten 100 Log-Einträge ansehen

```sh
x claw log --last 100
```

Szenario: Die vollständige historische Protokollausgabe ansehen

```sh
x claw log --all
```

Szenario: Die vollständigen Protokolle einschließlich der claw-Debug-Informationen ansehen

```sh
x claw log --debug
```

- **Verwendung**:

```sh
x claw service log [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--since` |  | Protokolle seit der angegebenen Zeit anzeigen |
| `--last` |  | Nur die letzten N Log-Einträge der obersten Ebene anzeigen |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--all` | Vollständige Historie ausgeben (standardmäßig werden die letzten 50 Einträge angezeigt) |
| `--debug` | Debug-Protokolle des claw-Moduls anzeigen (standardmäßig ausgeblendet) |


### x claw service install

x claw als Startdienst registrieren



::: tip Wenn der Dienst nicht läuft, wird er vor der Registrierung gestartet.
Nach der Registrierung startet claw beim Systemstart automatisch.
:::


- **Beispiele**:

Beispiel: claw als Startdienst registrieren

```sh
x claw service install
```

Beispiel: Autostart nach der Bereitstellung aktivieren

```sh
x claw service install
```

- **Verwendung**:

```sh
x claw service install
```

### x claw service uninstall

x claw aus den Startdiensten entfernen



::: tip
Der Dienst startet beim Systemstart nicht mehr automatisch, ein laufender Dienst wird jedoch nicht gestoppt.
:::


- **Beispiele**:

Beispiel: claw aus den Startdiensten entfernen

```sh
x claw service uninstall
```

Beispiel: Startdiensteinträge vor der Deinstallation bereinigen

```sh
x claw service uninstall
```

- **Verwendung**:

```sh
x claw service uninstall
```