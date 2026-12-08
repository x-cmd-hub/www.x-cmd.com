---
url: /pl/mod/webtop/--cfg.md
---
# x webtop --cfg

Zarządzanie konfiguracją

## Przykłady

Skonfigurowanie domyślnego środowiska systemu Ubuntu i środowiska pulpitu KDE

```sh
x webtop --cfg set os=ubuntu desktop=kde
```

Wyświetl wszystkie konfiguracje

```sh
x webtop --cfg cat
```

## Użycie

```sh
x webtop --cfg|cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x webtop --cfg cat](#x-webtop-cfg-cat) | Wyświetl element konfiguracji |
| [x webtop --cfg set](#x-webtop-cfg-set) | Skonfiguruj ustawienia uruchamiania kontenera Webtop |
| [x webtop --cfg get](#x-webtop-cfg-get) | Wyświetl konfigurację webtop |


### x webtop --cfg cat

Wyświetl element konfiguracji


- **Użycie**:

```sh
x webtop --cfg|cfg cat
```

### x webtop --cfg set

Skonfiguruj ustawienia uruchamiania kontenera Webtop


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x webtop --cfg set os=](#x-webtop-cfg-set-os) | środowisko systemowe |
| [x webtop --cfg set desktop=](#x-webtop-cfg-set-desktop) | środowisko pulpitu |
| [x webtop --cfg set timezone=](#x-webtop-cfg-set-timezone) | strefa czasowa |
| [x webtop --cfg set locale=](#x-webtop-cfg-set-locale) | locale (używane do sterowania językiem domyślnym) |
| [x webtop --cfg set user=](#x-webtop-cfg-set-user) | nazwa użytkownika uwierzytelniania HTTP Basic, domyślnie abc. |
| [x webtop --cfg set password=](#x-webtop-cfg-set-password) | hasło uwierzytelniania HTTP Basic, domyślnie abc. Jeśli nie ustawiono, uwierzytelnianie nie będzie wykonywane |


### x webtop --cfg set os=

środowisko systemowe


- **Użycie**:

```sh
x webtop --cfg|cfg set os= <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | `ubuntu` &#124; `debian` &#124; `alpine` &#124; `arch` &#124; `fedora` |


### x webtop --cfg set desktop=

środowisko pulpitu


- **Użycie**:

```sh
x webtop --cfg|cfg set desktop= <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | `kde` &#124; `mate` &#124; `xfce` &#124; `i3` &#124; `icewm` ... |


### x webtop --cfg set timezone=

strefa czasowa


- **Użycie**:

```sh
x webtop --cfg|cfg set timezone= <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | `auto` |


### x webtop --cfg set locale=

locale (używane do sterowania językiem domyślnym)


- **Użycie**:

```sh
x webtop --cfg|cfg set locale= <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | `auto` &#124; `en_US.UTF-8` |


### x webtop --cfg set user=

nazwa użytkownika uwierzytelniania HTTP Basic, domyślnie abc.


- **Użycie**:

```sh
x webtop --cfg|cfg set user= <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg set password=

hasło uwierzytelniania HTTP Basic, domyślnie abc. Jeśli nie ustawiono, uwierzytelnianie nie będzie wykonywane


- **Użycie**:

```sh
x webtop --cfg|cfg set password= <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg get

Wyświetl konfigurację webtop


- **Użycie**:

```sh
x webtop --cfg|cfg get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz konfiguracji<br>`os` &#124; `desktop` &#124; `timezone` &#124; `locale` &#124; `user` ... |
