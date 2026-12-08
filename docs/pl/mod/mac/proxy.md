---
url: /pl/mod/mac/proxy.md
---
# x mac proxy

Zarządzaj ustawieniami proxy sieci Wi-Fi. Skrót do 'x mac wifi proxy'.

## Przykłady

Pokaż bieżący stan proxy sieci Wi-Fi

```sh
m proxy
```

Włącz proxy sieci Wi-Fi i ustaw proxy na 127.0.0.1:8080

```sh
m proxy enable 127.0.0.1:8080
```

Włącz proxy sieci Wi-Fi i ustaw proxy na 127.0.0.1:8080

```sh
m proxy enable 8080
```

Wyłącz proxy sieci Wi-Fi

```sh
m proxy disable
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac proxy status](#x-mac-proxy-status) | Pokaż bieżący stan proxy sieci Wi-Fi |
| [x mac proxy enable](#x-mac-proxy-enable) | Włącz proxy sieci Wi-Fi i ustaw serwer oraz port proxy |
| [x mac proxy disable](#x-mac-proxy-disable) | Wyłącz proxy sieci Wi-Fi |


### x mac proxy status

Pokaż bieżący stan proxy sieci Wi-Fi


- **Użycie**:

```sh
x mac proxy status
```

### x mac proxy enable

Włącz proxy sieci Wi-Fi i ustaw serwer oraz port proxy


- **Użycie**:

```sh
x mac proxy enable <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Serwer i port proxy powinny mieć format &lt;server ip&gt;:&lt;port&gt; lub tylko &lt;port&gt; |


### x mac proxy disable

Wyłącz proxy sieci Wi-Fi


- **Użycie**:

```sh
x mac proxy disable
```