---
url: /de/mod/bwh/--cfg.md
---
# x bwh --cfg

Verwalten Sie die Konfigurationsdatei.


::: warning
Nachdem Sie mit dem Befehl x bwh --cfg load den Inhalt der betreffenden Datei geladen haben, können Sie den Inhalt der Datei im aktuellen Terminal nicht mit dem Befehl x bwh --cfg cat anzeigen.
:::


## Beispiele

Setzt den Wert des Konfigurationseintrags veid in der Konfigurationsdatei auf 1234567 und den Wert von apikey auf private_XXXXXXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXXXXXX
```

Ermittelt den Wert von veid in der Profildatei X und gibt ihn dann auf stdout aus

```sh
x bwh --cfg get --profile X veid
```

Ermittelt den Wert des entsprechenden Feldes in der config-yml-Datei, weist ihn der entsprechenden Variablen zu und gibt ihn auf stdout aus

```sh
x bwh --cfg var veid=veid && echo $veid
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x bwh --cfg init](#x-bwh-cfg-init) | VEID und API KEY erneut festlegen |
| [x bwh --cfg load](#x-bwh-cfg-load) | Lädt die Variablen, die die config-yml-Datei zur Erzeugung entsprechender Präfixe angeben, und verwendet die Standardconfig, wenn sie leer ist |
| [x bwh --cfg unload](#x-bwh-cfg-unload) | Entlädt die Variablen, die den vom config-yml-Datei erzeugten entsprechenden Präfix angeben |
| [x bwh --cfg reload](#x-bwh-cfg-reload) | Lädt die Variablen, die den vom config-yml-Datei erzeugten entsprechenden Präfix angeben, neu und verwendet die Standardconfig, wenn sie leer sind |
| [x bwh --cfg isloaded](#x-bwh-cfg-isloaded) | Ermittelt, ob die Variable mit dem angegebenen Variablenpräfix geladen wurde |
| [x bwh --cfg current](#x-bwh-cfg-current) | Aktuelle Profilinformationen anzeigen |
| [x bwh --cfg rm](#x-bwh-cfg-rm) | Konfigurationsdatei entfernen |
| [x bwh --cfg cat](#x-bwh-cfg-cat) | Konfigurationsdateien lesen und anzeigen |
| [x bwh --cfg set](#x-bwh-cfg-set) | Legt die Werte fest, die veid und apikey der Konfigurationseinträge in der Konfigurationsdatei entsprechen |
| [x bwh --cfg get](#x-bwh-cfg-get) | Ruft die Konfigurationsinformationen der Konfigurationsdatei ab |
| [x bwh --cfg var](#x-bwh-cfg-var) | Legt Variablen für Konfigurationsdateien fest |


### x bwh --cfg init

VEID und API KEY erneut festlegen


- **Beispiele**:

VEID und API KEY erneut festlegen

```sh
x bwh --cfg init <VEID> <API KEY>
```

- **Verwendung**:

```sh
x bwh --cfg init <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | veid |
| `#2` | apikey |


### x bwh --cfg load

Lädt die Variablen, die die config-yml-Datei zur Erzeugung entsprechender Präfixe angeben, und verwendet die Standardconfig, wenn sie leer ist


- **Beispiele**:

Lädt die angegebene config-yml-Datei

```sh
x bwh --cfg load <config yml file>
```

- **Verwendung**:

```sh
x bwh --cfg load
```

### x bwh --cfg unload

Entlädt die Variablen, die den vom config-yml-Datei erzeugten entsprechenden Präfix angeben


- **Beispiele**:

Entlädt die angegebene config-yml-Datei

```sh
x bwh --cfg unload <config yml file>
```

- **Verwendung**:

```sh
x bwh --cfg unload
```

### x bwh --cfg reload

Lädt die Variablen, die den vom config-yml-Datei erzeugten entsprechenden Präfix angeben, neu und verwendet die Standardconfig, wenn sie leer sind


- **Beispiele**:

Lädt die angegebene config-yml-Datei neu

```sh
x bwh --cfg reload <config yml file>
```

- **Verwendung**:

```sh
x bwh --cfg reload
```

### x bwh --cfg isloaded

Ermittelt, ob die Variable mit dem angegebenen Variablenpräfix geladen wurde


- **Verwendung**:

```sh
x bwh --cfg isloaded
```

### x bwh --cfg current

Aktuelle Profilinformationen anzeigen


- **Verwendung**:

```sh
x bwh --cfg current
```

### x bwh --cfg rm

Konfigurationsdatei entfernen


- **Beispiele**:

Entfernt die Profilinformationen mit dem Namen test

```sh
x bwh --cfg rm --profile test
```

- **Verwendung**:

```sh
x bwh --cfg rm <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg cat

Konfigurationsdateien lesen und anzeigen


- **Beispiele**:

Liest und zeigt den Inhalt der Konfigurationsdatei demo_config.yml an

```sh
x bwh --cfg cat --config demo_config.yml
```

- **Verwendung**:

```sh
x bwh --cfg cat
```

### x bwh --cfg set

Legt die Werte fest, die veid und apikey der Konfigurationseinträge in der Konfigurationsdatei entsprechen


- **Beispiele**:

Setzt den Wert des Konfigurationseintrags veid in der Konfigurationsdatei auf 1234567 und den Wert von apikey auf private_XXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXX
```

- **Verwendung**:

```sh
x bwh --cfg set <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg get

Ruft die Konfigurationsinformationen der Konfigurationsdatei ab


- **Beispiele**:

Ruft den Wert des veid ab, dessen Profilname test ist

```sh
x bwh --cfg get --profile test veid
```

- **Verwendung**:

```sh
x bwh --cfg get <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg var

Legt Variablen für Konfigurationsdateien fest


- **Beispiele**:

Setzt den Wert der Profilvariablen veid auf den Wert von veid und gibt den Wert von veid auf der Standardausgabe aus

```sh
x bwh --cfg var veid=veid && echo $veid
```

- **Verwendung**:

```sh
x bwh --cfg var <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` |  |
