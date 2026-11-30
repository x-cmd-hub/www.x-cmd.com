---
url: /de/mod/bwh/current.md
---
# x bwh current

Anzeigen oder Ändern der aktuellen VPS-Konfiguration.

## Beispiele

Setzt die VEID für die aktuelle Umgebung.  Damit wird festgelegt, auf welche VPS sich die nachfolgenden Befehle auswirken.

```sh
x bwh current set veid=<new_veid>
```

Gibt die aktuelle VPS-Konfiguration (Konfigurationspfad, Profilname, VEID, API-Schlüssel und Proxy-Einstellungen) auf der Konsole aus.

```sh
x bwh current print
```

Ermittelt den Pfad zur aktuellen VPS-Konfigurationsdatei und weist ihn der Variable `x_` zu.

```sh
`x bwh current get_ config` or `x bwh current config_`
echo "$x_"

```

Ermittelt die VEID des aktuell ausgewählten VPS.

```sh
x bwh current getor veid
```

Setzt den API-Schlüssel für die aktuelle VPS.

```sh
x bwh current import apikey:=<API KEY>
```

Löscht die Konfigurationsvariablen der aktuellen VPS.

```sh
x bwh current clear
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x bwh current set](#x-bwh-current-set) | Setze den Wert des aktuellen VPS-Feldes, speichere ihn in der aktuellen Umgebung als Variable und setze mehrere Felder gleichzeitig |
| [x bwh current ls](#x-bwh-current-ls) | Listet die Werte aller Felder des aktuellen VPS auf |
| [x bwh current lsi](#x-bwh-current-lsi) | Listet alle Felder des aktuellen VPS und die zugehörigen Umgebungsvariablen auf |
| [x bwh current get](#x-bwh-current-get) | Ermittle den Wert des entsprechenden Feldes des aktuellen VPS und gib ihn auf stdout aus |
| [x bwh current get_](#x-bwh-current-get) | Ermittle den Wert des zum aktuellen VPS gehörenden Feldes profile und weise ihn der angegebenen Variable `x_` zu |
| [x bwh current getor](#x-bwh-current-getor) | Ermittle den Wert des zum aktuellen VPS gehörenden Feldes, verwende ansonsten den Standardwert und gib ihn auf stdout aus |
| [x bwh current print](#x-bwh-current-print) | Zeige die angegebenen Parameterinformationen des aktuellen VPS an |
| [x bwh current import](#x-bwh-current-import) | Ermittle den Wert des zum aktuellen VPS gehörenden Feldes und weise ihn der entsprechenden Variable zu, mehrere Variablen können gleichzeitig zugewiesen werden |
| [x bwh current clear](#x-bwh-current-clear) | Leere die angegebene config-yml-Datei, bei leerer Angabe wird die Standardkonfiguration verwendet |
| [x bwh current let](#x-bwh-current-let) | TODO |


### x bwh current set

Setze den Wert des aktuellen VPS-Feldes, speichere ihn in der aktuellen Umgebung als Variable und setze mehrere Felder gleichzeitig


- **Verwendung**:

```sh
x bwh current set
```

### x bwh current ls

Listet die Werte aller Felder des aktuellen VPS auf


- **Verwendung**:

```sh
x bwh current ls
```

### x bwh current lsi

Listet alle Felder des aktuellen VPS und die zugehörigen Umgebungsvariablen auf


- **Verwendung**:

```sh
x bwh current lsi
```

### x bwh current get

Ermittle den Wert des entsprechenden Feldes des aktuellen VPS und gib ihn auf stdout aus


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x bwh current get veid](#x-bwh-current-get-veid) | Zeige die VEID des aktuellen VPS an |
| [x bwh current get apikey](#x-bwh-current-get-apikey) | Zeige den API Key des aktuellen VPS an |
| [x bwh current get config](#x-bwh-current-get-config) | Zeige den Pfad zur Konfigurationsdatei des aktuellen VPS an |
| [x bwh current get profile](#x-bwh-current-get-profile) | Zeige den Wert des Feldes profile name der Umgebung des aktuellen VPS an |


### x bwh current get veid

Zeige die VEID des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current get veid
```

### x bwh current get apikey

Zeige den API Key des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current get apikey
```

### x bwh current get config

Zeige den Pfad zur Konfigurationsdatei des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current get config
```

### x bwh current get profile

Zeige den Wert des Feldes profile name der Umgebung des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current get profile
```

### x bwh current get_

Ermittle den Wert des zum aktuellen VPS gehörenden Feldes profile und weise ihn der angegebenen Variable `x_` zu


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x bwh current get_ config](#x-bwh-current-get-config) | Zeige den Pfad zur Konfigurationsdatei des aktuellen VPS an |
| [x bwh current get_ profile](#x-bwh-current-get-profile) | Zeige den Wert des Feldes profile name der Umgebung des aktuellen VPS an |
| [x bwh current get_ veid](#x-bwh-current-get-veid) | Zeige die VEID des aktuellen VPS an |
| [x bwh current get_ apikey](#x-bwh-current-get-apikey) | Zeige den API Key des aktuellen VPS an |


### x bwh current get_ config

Zeige den Pfad zur Konfigurationsdatei des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current get_ config
```

### x bwh current get_ profile

Zeige den Wert des Feldes profile name der Umgebung des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current get_ profile
```

### x bwh current get_ veid

Zeige die VEID des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current get_ veid
```

### x bwh current get_ apikey

Zeige den API Key des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current get_ apikey
```

### x bwh current getor

Ermittle den Wert des zum aktuellen VPS gehörenden Feldes, verwende ansonsten den Standardwert und gib ihn auf stdout aus


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x bwh current getor veid](#x-bwh-current-getor-veid) | Ermittle den Wert des Feldes VEID des aktuellen VPS und gib ihn auf stdout aus |
| [x bwh current getor apikey](#x-bwh-current-getor-apikey) | Ermittle den Wert des Feldes API Key des aktuellen VPS und gib ihn auf stdout aus |
| [x bwh current getor config](#x-bwh-current-getor-config) | Ermittle den Pfad zur Konfigurationsdatei des aktuellen VPS und gib ihn auf stdout aus |
| [x bwh current getor profile](#x-bwh-current-getor-profile) | Ermittle den Wert des Feldes name der Konfigurationsdatei der Umgebung des aktuellen VPS und gib ihn auf stdout aus |


### x bwh current getor veid

Ermittle den Wert des Feldes VEID des aktuellen VPS und gib ihn auf stdout aus


- **Verwendung**:

```sh
x bwh current getor veid
```

### x bwh current getor apikey

Ermittle den Wert des Feldes API Key des aktuellen VPS und gib ihn auf stdout aus


- **Verwendung**:

```sh
x bwh current getor apikey
```

### x bwh current getor config

Ermittle den Pfad zur Konfigurationsdatei des aktuellen VPS und gib ihn auf stdout aus


- **Verwendung**:

```sh
x bwh current getor config
```

### x bwh current getor profile

Ermittle den Wert des Feldes name der Konfigurationsdatei der Umgebung des aktuellen VPS und gib ihn auf stdout aus


- **Verwendung**:

```sh
x bwh current getor profile
```

### x bwh current print

Zeige die angegebenen Parameterinformationen des aktuellen VPS an


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x bwh current print config](#x-bwh-current-print-config) | Die aktuelle Konfigurationsinformationsdatei des VPS |
| [x bwh current print profile](#x-bwh-current-print-profile) | Das Profil der aktuellen VPS-Umgebung |
| [x bwh current print veid](#x-bwh-current-print-veid) | Zeige die VEID des aktuellen VPS an |
| [x bwh current print apikey](#x-bwh-current-print-apikey) | Zeige den API Key des aktuellen VPS an |
| [x bwh current print proxy](#x-bwh-current-print-proxy) | Zeige die Proxy-Informationen des aktuellen VPS an |


### x bwh current print config

Die aktuelle Konfigurationsinformationsdatei des VPS


- **Verwendung**:

```sh
x bwh current print config
```

### x bwh current print profile

Das Profil der aktuellen VPS-Umgebung


- **Verwendung**:

```sh
x bwh current print profile
```

### x bwh current print veid

Zeige die VEID des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current print veid
```

### x bwh current print apikey

Zeige den API Key des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current print apikey
```

### x bwh current print proxy

Zeige die Proxy-Informationen des aktuellen VPS an


- **Verwendung**:

```sh
x bwh current print proxy
```

### x bwh current import

Ermittle den Wert des zum aktuellen VPS gehörenden Feldes und weise ihn der entsprechenden Variable zu, mehrere Variablen können gleichzeitig zugewiesen werden


- **Verwendung**:

```sh
x bwh current import
```

### x bwh current clear

Leere die angegebene config-yml-Datei, bei leerer Angabe wird die Standardkonfiguration verwendet


- **Verwendung**:

```sh
x bwh current clear
```

### x bwh current let

TODO


- **Verwendung**:

```sh
x bwh current let
```