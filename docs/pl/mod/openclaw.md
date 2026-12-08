---
url: /pl/mod/openclaw.md
---
# x openclaw

OpenClaw to osobisty asystent AI działający lokalnie na Twoim urządzeniu.

Ten moduł zapewnia jednoklikowe inicjowanie środowiska z automatycznym wykrywaniem i instalacją OpenClaw oraz jego najnowszych zależności.

Projekt: https://github.com/openclaw/openclaw

## Przykłady

Zainstaluj OpenClaw i wszystkie wymagane zależności najnowszej wersji.

```sh
x openclaw --install
```

Skonfiguruj integrację OpenClaw z WXwork

```sh
x openclaw --setup qywx
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x openclaw --install](/pl/mod/openclaw/--install.md) | Zainstaluj OpenClaw i jego najnowsze zależności środowiska. |
| [x openclaw --uninstall](/pl/mod/openclaw/--uninstall.md) | Odinstaluj OpenClaw wraz z plikami binarnymi, usługą bramy, plikami konfiguracji i przestrzenią roboczą. |
| [x openclaw --setup](/pl/mod/openclaw/--setup.md) | Szybko skonfiguruj modele OpenClaw, oprogramowanie czatu itp. |
| [x openclaw service](/pl/mod/openclaw/service.md) | Zarządzaj usługą bramy |
