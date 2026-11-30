---
url: /de/mod/mac/wifi.md
---
# x mac wifi

Wi-Fi-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac wifi scan](#x-mac-wifi-scan) | Alle Wi-Fi-Schnittstellen und verfügbare Wi-Fi-Netzwerke in der Nähe scannen |
| [x mac wifi status](#x-mac-wifi-status) | Wi-Fi-Status abrufen |
| [x mac wifi enable](#x-mac-wifi-enable) | Wi-Fi aktivieren |
| [x mac wifi disable](#x-mac-wifi-disable) | Wi-Fi deaktivieren |
| [x mac wifi connect](#x-mac-wifi-connect) | Mit dem angegebenen Wi-Fi-Netzwerk verbinden |
| [x mac wifi prefer](#x-mac-wifi-prefer) | Verwaltete bevorzugte/gespeicherte Wi-Fi-Netzwerke |
| [x mac wifi proxy](#x-mac-wifi-proxy) | Wi-Fi-Netzwerk-Proxy-Einstellungen verwalten |


### x mac wifi scan

Alle Wi-Fi-Schnittstellen und verfügbare Wi-Fi-Netzwerke in der Nähe scannen


- **Verwendung**:

```sh
x mac wifi scan
```

### x mac wifi status

Wi-Fi-Status abrufen


- **Verwendung**:

```sh
x mac wifi status
```

### x mac wifi enable

Wi-Fi aktivieren


- **Verwendung**:

```sh
x mac wifi enable
```

### x mac wifi disable

Wi-Fi deaktivieren


- **Verwendung**:

```sh
x mac wifi disable
```

### x mac wifi connect

Mit dem angegebenen Wi-Fi-Netzwerk verbinden


- **Verwendung**:

```sh
x mac wifi connect <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Wi-Fi-Name |
| `#2` | Wi-Fi-Passwort |


### x mac wifi prefer

Verwaltete bevorzugte/gespeicherte Wi-Fi-Netzwerke


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mac wifi prefer ls](#x-mac-wifi-prefer-ls) | Bevorzugte/gespeicherte Wi-Fi-Netzwerke auflisten |
| [x mac wifi prefer forget](#x-mac-wifi-prefer-forget) | Bevorzugtes/gespeichertes Wi-Fi-Netzwerk vergessen |


### x mac wifi prefer ls

Bevorzugte/gespeicherte Wi-Fi-Netzwerke auflisten


- **Verwendung**:

```sh
x mac wifi prefer ls
```

### x mac wifi prefer forget

Bevorzugtes/gespeichertes Wi-Fi-Netzwerk vergessen


- **Verwendung**:

```sh
x mac wifi prefer forget <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Wi-Fi-Name |


### x mac wifi proxy

Wi-Fi-Netzwerk-Proxy-Einstellungen verwalten


- **Beispiele**:

Aktuellen Status des Wi-Fi-Netzwerk-Proxys anzeigen

```sh
x mac wifi proxy
```

Wi-Fi-Netzwerk-Proxy aktivieren und den Proxy auf 127.0.0.1:8080 setzen

```sh
x mac wifi proxy enable 127.0.0.1:8080
```

Wi-Fi-Netzwerk-Proxy aktivieren und den Proxy auf 127.0.0.1:8080 setzen

```sh
x mac wifi proxy enable 8080
```

Den Wi-Fi-Netzwerk-Proxy deaktivieren

```sh
x mac wifi proxy disable
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mac wifi proxy status](#x-mac-wifi-proxy-status) | Aktuellen Status des Wi-Fi-Netzwerk-Proxys anzeigen |
| [x mac wifi proxy enable](#x-mac-wifi-proxy-enable) | Wi-Fi-Netzwerk-Proxy aktivieren und Proxy-Server sowie Port festlegen |
| [x mac wifi proxy disable](#x-mac-wifi-proxy-disable) | Wi-Fi-Netzwerk-Proxy deaktivieren |


### x mac wifi proxy status

Aktuellen Status des Wi-Fi-Netzwerk-Proxys anzeigen


- **Verwendung**:

```sh
x mac wifi proxy status
```

### x mac wifi proxy enable

Wi-Fi-Netzwerk-Proxy aktivieren und Proxy-Server sowie Port festlegen


- **Verwendung**:

```sh
x mac wifi proxy enable <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Proxy-Server und Port sollte im Format &lt;server ip&gt;:&lt;port&gt; angegeben werden, oder nur &lt;port&gt; |


### x mac wifi proxy disable

Wi-Fi-Netzwerk-Proxy deaktivieren


- **Verwendung**:

```sh
x mac wifi proxy disable
```