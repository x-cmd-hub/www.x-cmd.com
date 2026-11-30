---
url: /de/mod/webtop/--cfg.md
---
# x webtop --cfg

Konfigurationsverwaltung

## Beispiele

Einrichten der standardmäßigen Ubuntu-Systemumgebung und der KDE-Desktop-Umgebung

```sh
x webtop --cfg set os=ubuntu desktop=kde
```

Alle Konfigurationen anzeigen

```sh
x webtop --cfg cat
```

## Verwendung

```sh
x webtop --cfg|cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x webtop --cfg cat](#x-webtop-cfg-cat) | Ausgabekonfigurationselement |
| [x webtop --cfg set](#x-webtop-cfg-set) | Startkonfiguration für den Webtop-Container einrichten |
| [x webtop --cfg get](#x-webtop-cfg-get) | Webtop-Konfiguration ausgeben |


### x webtop --cfg cat

Ausgabekonfigurationselement


- **Verwendung**:

```sh
x webtop --cfg|cfg cat
```

### x webtop --cfg set

Startkonfiguration für den Webtop-Container einrichten


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x webtop --cfg set os=](#x-webtop-cfg-set-os) | Systemumgebung |
| [x webtop --cfg set desktop=](#x-webtop-cfg-set-desktop) | Desktop-Umgebung |
| [x webtop --cfg set timezone=](#x-webtop-cfg-set-timezone) | Zeitzone |
| [x webtop --cfg set locale=](#x-webtop-cfg-set-locale) | Gebietsschema (steuert die Standardsprache) |
| [x webtop --cfg set user=](#x-webtop-cfg-set-user) | HTTP-Basic-Auth-Benutzername, abc ist der Standard. |
| [x webtop --cfg set password=](#x-webtop-cfg-set-password) | HTTP-Basic-Auth-Passwort, abc ist der Standard. Ohne Festlegung erfolgt keine Authentifizierung |


### x webtop --cfg set os=

Systemumgebung


- **Verwendung**:

```sh
x webtop --cfg|cfg set os= <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | `ubuntu` &#124; `debian` &#124; `alpine` &#124; `arch` &#124; `fedora` |


### x webtop --cfg set desktop=

Desktop-Umgebung


- **Verwendung**:

```sh
x webtop --cfg|cfg set desktop= <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | `kde` &#124; `mate` &#124; `xfce` &#124; `i3` &#124; `icewm` ... |


### x webtop --cfg set timezone=

Zeitzone


- **Verwendung**:

```sh
x webtop --cfg|cfg set timezone= <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | `auto` |


### x webtop --cfg set locale=

Gebietsschema (steuert die Standardsprache)


- **Verwendung**:

```sh
x webtop --cfg|cfg set locale= <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | `auto` &#124; `en_US.UTF-8` |


### x webtop --cfg set user=

HTTP-Basic-Auth-Benutzername, abc ist der Standard.


- **Verwendung**:

```sh
x webtop --cfg|cfg set user= <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg set password=

HTTP-Basic-Auth-Passwort, abc ist der Standard. Ohne Festlegung erfolgt keine Authentifizierung


- **Verwendung**:

```sh
x webtop --cfg|cfg set password= <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg get

Webtop-Konfiguration ausgeben


- **Verwendung**:

```sh
x webtop --cfg|cfg get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Konfigurationsschlüssel<br>`os` &#124; `desktop` &#124; `timezone` &#124; `locale` &#124; `user` ... |
