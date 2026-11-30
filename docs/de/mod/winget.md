---
url: /de/mod/winget.md
---
# x winget

Paket Windows über die Befehlszeile in WSL2- oder Git-Bash-Terminals schnell installieren, aktualisieren und verwalten

## Beispiele

Alle installierte Software auflisten

```sh
x winget ls
```

7zip mit winget installieren

```sh
x winget install 7zip
```

Die Bildquelle auf den chinesischen Inlands-Mirrorserver setzen

```sh
x winget mirror set ustc
```

Die Proxy-Server-Parameter auf 127.0.0.1:8080 setzen

```sh
x winget proxy use 127.0.0.1:8080
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x winget mirror](/de/mod/winget/mirror.md) | Die Spiegelquelle von winget verwalten |
| [x winget install](/de/mod/winget/install.md) | Die angegebene Anwendung installieren |
| [x winget proxy](/de/mod/winget/proxy.md) | Den von winget verwendeten aktuellen Proxy anzeigen oder ändern |
| [x winget ls](/de/mod/winget/ls.md) | Installierte Software auflisten |
| [x winget la](/de/mod/winget/la.md) | Installierbare Software auflisten |
| [x winget ddgo](/de/mod/winget/ddgo.md) | DuckDuckGo verwenden, um auf learn.microsoft.com und github.com/microsoft/winget-pkgs nach relevanten Informationen zu suchen |
| [x winget ddgoai](/de/mod/winget/ddgoai.md) | Mit DuckDuckGo und dem KI-Modul Informationen von learn.microsoft.com und github.com/microsoft/winget-pkgs zusammenfassen und filtern |
| [x winget --](/de/mod/winget/--.md) | Den nativen winget-Befehl ausführen |
