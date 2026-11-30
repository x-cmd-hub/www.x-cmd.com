---
url: /de/mod/proxy.md
---
# x proxy

Proxy-Einstellungswerkzeug

## Beispiele

Setze alle proxybezogenen Umgebungsvariablen auf 127.0.0.1:7070

```sh
x proxy set 127.0.0.1:7070
```

Alle Proxy-Einstellungen in der Shell-Umgebung entfernen

```sh
x proxy unset
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x proxy set](/de/mod/proxy/set.md) | Setze den Proxy in der Shell-Umgebung; ohne Parameter werden die aktuellen Einstellungen angezeigt (z. B. http_proxy, https_proxy) |
| [x proxy unset](/de/mod/proxy/unset.md) | Alle Proxy-Einstellungen in der Shell-Umgebung entfernen |
| [x proxy ls](/de/mod/proxy/ls.md) | Alle proxybezogenen Umgebungsvariablen anzeigen |
