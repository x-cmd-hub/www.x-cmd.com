---
url: /de/mod/mac/proxy.md
---
# x mac proxy

Wi-Fi-Netzwerk-Proxy-Einstellungen verwalten. Kurzform für 'x mac wifi proxy'.

## Beispiele

Aktuellen Status des Wi-Fi-Netzwerk-Proxys anzeigen

```sh
m proxy
```

Wi-Fi-Netzwerk-Proxy aktivieren und den Proxy auf 127.0.0.1:8080 setzen

```sh
m proxy enable 127.0.0.1:8080
```

Wi-Fi-Netzwerk-Proxy aktivieren und den Proxy auf 127.0.0.1:8080 setzen

```sh
m proxy enable 8080
```

Den Wi-Fi-Netzwerk-Proxy deaktivieren

```sh
m proxy disable
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac proxy status](#x-mac-proxy-status) | Aktuellen Status des Wi-Fi-Netzwerk-Proxys anzeigen |
| [x mac proxy enable](#x-mac-proxy-enable) | Wi-Fi-Netzwerk-Proxy aktivieren und Proxy-Server sowie Port festlegen |
| [x mac proxy disable](#x-mac-proxy-disable) | Wi-Fi-Netzwerk-Proxy deaktivieren |


### x mac proxy status

Aktuellen Status des Wi-Fi-Netzwerk-Proxys anzeigen


- **Verwendung**:

```sh
x mac proxy status
```

### x mac proxy enable

Wi-Fi-Netzwerk-Proxy aktivieren und Proxy-Server sowie Port festlegen


- **Verwendung**:

```sh
x mac proxy enable <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Proxy-Server und Port sollte im Format &lt;server ip&gt;:&lt;port&gt; angegeben werden, oder nur &lt;port&gt; |


### x mac proxy disable

Wi-Fi-Netzwerk-Proxy deaktivieren


- **Verwendung**:

```sh
x mac proxy disable
```