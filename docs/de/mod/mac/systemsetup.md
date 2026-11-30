---
url: /de/mod/mac/systemsetup.md
---
# x mac systemsetup

Systemeinstellungen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac systemsetup report](#x-mac-systemsetup-report) | Systemeinstellungsbericht anzeigen, einschließlich Zeitzone, Startvolume, Status des Fernzugriffs und mehr |
| [x mac systemsetup time](#x-mac-systemsetup-time) | Systemzeit abrufen oder festlegen |
| [x mac systemsetup date](#x-mac-systemsetup-date) | Systemdatum abrufen oder festlegen |
| [x mac systemsetup timezone](#x-mac-systemsetup-timezone) | Aktuelle Zeitzone abrufen oder festlegen |
| [x mac systemsetup startupdisk](#x-mac-systemsetup-startupdisk) | Startvolume abrufen oder festlegen |
| [x mac systemsetup attr](#x-mac-systemsetup-attr) | Systemeigenschaften abfragen oder festlegen |


### x mac systemsetup report

Systemeinstellungsbericht anzeigen, einschließlich Zeitzone, Startvolume, Status des Fernzugriffs und mehr


- **Verwendung**:

```sh
x mac systemsetup|ss report
```

### x mac systemsetup time

Systemzeit abrufen oder festlegen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mac systemsetup time get](#x-mac-systemsetup-time-get) | Systemzeit abrufen |
| [x mac systemsetup time set](#x-mac-systemsetup-time-set) | Systemzeit festlegen |


### x mac systemsetup time get

Systemzeit abrufen


- **Verwendung**:

```sh
x mac systemsetup|ss time get
```

### x mac systemsetup time set

Systemzeit festlegen


- **Verwendung**:

```sh
x mac systemsetup|ss time set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zeit (hh:mm:ss) |


### x mac systemsetup date

Systemdatum abrufen oder festlegen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mac systemsetup date get](#x-mac-systemsetup-date-get) | Systemdatum abrufen |
| [x mac systemsetup date set](#x-mac-systemsetup-date-set) | Systemdatum festlegen |


### x mac systemsetup date get

Systemdatum abrufen


- **Verwendung**:

```sh
x mac systemsetup|ss date get
```

### x mac systemsetup date set

Systemdatum festlegen


- **Verwendung**:

```sh
x mac systemsetup|ss date set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Datum (mm:dd:yy) |


### x mac systemsetup timezone

Aktuelle Zeitzone abrufen oder festlegen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mac systemsetup timezone ls](#x-mac-systemsetup-timezone-ls) | Vom System unterstützte Zeitzonen auflisten |
| [x mac systemsetup timezone get](#x-mac-systemsetup-timezone-get) | Vom System verwendete Zeitzone abrufen |
| [x mac systemsetup timezone set](#x-mac-systemsetup-timezone-set) | Vom System verwendete Zeitzone festlegen |


### x mac systemsetup timezone ls

Vom System unterstützte Zeitzonen auflisten


- **Verwendung**:

```sh
x mac systemsetup|ss timezone|tz ls
```

### x mac systemsetup timezone get

Vom System verwendete Zeitzone abrufen


- **Verwendung**:

```sh
x mac systemsetup|ss timezone|tz get
```

### x mac systemsetup timezone set

Vom System verwendete Zeitzone festlegen


- **Verwendung**:

```sh
x mac systemsetup|ss timezone|tz set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zeitzone |


### x mac systemsetup startupdisk

Startvolume abrufen oder festlegen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mac systemsetup startupdisk ls](#x-mac-systemsetup-startupdisk-ls) | Alle verfügbaren Startvolumes auflisten |
| [x mac systemsetup startupdisk get](#x-mac-systemsetup-startupdisk-get) | Vom System verwendeten Startvolume-Pfad abrufen |
| [x mac systemsetup startupdisk set](#x-mac-systemsetup-startupdisk-set) | Vom System verwendeten Startvolume-Pfad festlegen |


### x mac systemsetup startupdisk ls

Alle verfügbaren Startvolumes auflisten


- **Verwendung**:

```sh
x mac systemsetup|ss startupdisk|sdisk ls
```

### x mac systemsetup startupdisk get

Vom System verwendeten Startvolume-Pfad abrufen


- **Verwendung**:

```sh
x mac systemsetup|ss startupdisk|sdisk get
```

### x mac systemsetup startupdisk set

Vom System verwendeten Startvolume-Pfad festlegen


- **Verwendung**:

```sh
x mac systemsetup|ss startupdisk|sdisk set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zum Startvolume |


### x mac systemsetup attr

Systemeigenschaften abfragen oder festlegen


- **Beispiele**:

Ruhezeit des Computers vor dem Wechsel in den Ruhezustand abrufen

```sh
x mac ss attr sleep
```

Ruhezeit vor dem Wechsel in den Ruhezustand auf 2 Minuten festlegen

```sh
x mac ss attr sleep 2
```

- **Verwendung**:

```sh
x mac systemsetup|ss attr <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Systemeigenschaften<br>`networktime` &#124; `wakeon-net` &#124; `wakeon-modem` &#124; `restart-freeze` &#124; `restart-powerfailure` ... |
| `#2` | Attributwerte |
