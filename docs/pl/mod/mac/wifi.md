---
url: /pl/mod/mac/wifi.md
---
# x mac wifi

Zarządzanie Wi-Fi

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac wifi scan](#x-mac-wifi-scan) | Skanuj wszystkie interfejsy wifi i dostępne sieci wifi w pobliżu |
| [x mac wifi status](#x-mac-wifi-status) | Pobierz stan Wi-Fi |
| [x mac wifi enable](#x-mac-wifi-enable) | Włącz Wi-Fi |
| [x mac wifi disable](#x-mac-wifi-disable) | Wyłącz Wi-Fi |
| [x mac wifi connect](#x-mac-wifi-connect) | Połącz się z wskazaną siecią Wi-Fi |
| [x mac wifi prefer](#x-mac-wifi-prefer) | Zarządzane preferowane/zapamiętane sieci Wi-Fi |
| [x mac wifi proxy](#x-mac-wifi-proxy) | Zarządzaj ustawieniami proxy sieci Wi-Fi |


### x mac wifi scan

Skanuj wszystkie interfejsy wifi i dostępne sieci wifi w pobliżu


- **Użycie**:

```sh
x mac wifi scan
```

### x mac wifi status

Pobierz stan Wi-Fi


- **Użycie**:

```sh
x mac wifi status
```

### x mac wifi enable

Włącz Wi-Fi


- **Użycie**:

```sh
x mac wifi enable
```

### x mac wifi disable

Wyłącz Wi-Fi


- **Użycie**:

```sh
x mac wifi disable
```

### x mac wifi connect

Połącz się z wskazaną siecią Wi-Fi


- **Użycie**:

```sh
x mac wifi connect <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa Wi-Fi |
| `#2` | hasło Wi-Fi |


### x mac wifi prefer

Zarządzane preferowane/zapamiętane sieci Wi-Fi


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mac wifi prefer ls](#x-mac-wifi-prefer-ls) | Wypisz preferowane/zapamiętane sieci Wi-Fi |
| [x mac wifi prefer forget](#x-mac-wifi-prefer-forget) | Zapomnij preferowaną/zapamiętaną sieć Wi-Fi |


### x mac wifi prefer ls

Wypisz preferowane/zapamiętane sieci Wi-Fi


- **Użycie**:

```sh
x mac wifi prefer ls
```

### x mac wifi prefer forget

Zapomnij preferowaną/zapamiętaną sieć Wi-Fi


- **Użycie**:

```sh
x mac wifi prefer forget <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa Wi-Fi |


### x mac wifi proxy

Zarządzaj ustawieniami proxy sieci Wi-Fi


- **Przykłady**:

Pokaż bieżący stan proxy sieci Wi-Fi

```sh
x mac wifi proxy
```

Włącz proxy sieci Wi-Fi i ustaw proxy na 127.0.0.1:8080

```sh
x mac wifi proxy enable 127.0.0.1:8080
```

Włącz proxy sieci Wi-Fi i ustaw proxy na 127.0.0.1:8080

```sh
x mac wifi proxy enable 8080
```

Wyłącz proxy sieci Wi-Fi

```sh
x mac wifi proxy disable
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mac wifi proxy status](#x-mac-wifi-proxy-status) | Pokaż bieżący stan proxy sieci Wi-Fi |
| [x mac wifi proxy enable](#x-mac-wifi-proxy-enable) | Włącz proxy sieci Wi-Fi i ustaw serwer oraz port proxy |
| [x mac wifi proxy disable](#x-mac-wifi-proxy-disable) | Wyłącz proxy sieci Wi-Fi |


### x mac wifi proxy status

Pokaż bieżący stan proxy sieci Wi-Fi


- **Użycie**:

```sh
x mac wifi proxy status
```

### x mac wifi proxy enable

Włącz proxy sieci Wi-Fi i ustaw serwer oraz port proxy


- **Użycie**:

```sh
x mac wifi proxy enable <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Serwer i port proxy powinny mieć format &lt;server ip&gt;:&lt;port&gt; lub tylko &lt;port&gt; |


### x mac wifi proxy disable

Wyłącz proxy sieci Wi-Fi


- **Użycie**:

```sh
x mac wifi proxy disable
```