---
url: /de/mod/umami/cfg.md
---
# x umami cfg

Konfiguration des umami-Moduls verwalten

## Verwendung

```sh
x umami cfg|--cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x umami cfg cat](#x-umami-cfg-cat) | Konfigurationseintrag ausgeben |
| [x umami cfg set](#x-umami-cfg-set) | Umami-Modul konfigurieren |


### x umami cfg cat

Konfigurationseintrag ausgeben


- **Verwendung**:

```sh
x umami cfg|--cfg cat
```

### x umami cfg set

Umami-Modul konfigurieren


- **Beispiele**:

Zugriffstoken festlegen

```sh
x umami cfg set token=<your-token>
```

Token und Endpunkt festlegen

```sh
x umami cfg set token=<token> endpoint=<endpoint>
```

Token mit Profil festlegen

```sh
x umami cfg set token=<token> --profile myprofile
```

Aktuelle Konfiguration anzeigen

```sh
x umami cfg cat
```

- **Verwendung**:

```sh
x umami cfg|--cfg set <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |
