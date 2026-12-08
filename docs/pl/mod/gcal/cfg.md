---
url: /pl/mod/gcal/cfg.md
---
# x gcal cfg

Zarządzaj plikami konfiguracji i preferencjami, takimi jak kod kraju i typ kalendarza

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gcal cfg clear](#x-gcal-cfg-clear) | Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji |
| [x gcal cfg cat](#x-gcal-cfg-cat) | Wyświetl wszystkie bieżące wartości w sesji |
| [x gcal cfg set](#x-gcal-cfg-set) | Ustaw wartości domyślne dla bieżącej sesji, w tym kod kraju i typ kalendarza |


### x gcal cfg clear

Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji


- **Użycie**:

```sh
x gcal cfg|--cfg clear
```

### x gcal cfg cat

Wyświetl wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x gcal cfg|--cfg cat
```

### x gcal cfg set

Ustaw wartości domyślne dla bieżącej sesji, w tym kod kraju i typ kalendarza


- **Użycie**:

```sh
x gcal cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gcal cfg set cc=](#x-gcal-cfg-set-cc) | Domyślny kod kraju dla kalendarzy świątecznych |
| [x gcal cfg set type=](#x-gcal-cfg-set-type) | Typ formatu kalendarza |


### x gcal cfg set cc=

Domyślny kod kraju dla kalendarzy świątecznych


- **Użycie**:

```sh
x gcal cfg|--cfg set cc=
```

### x gcal cfg set type=

Typ formatu kalendarza


- **Użycie**:

```sh
x gcal cfg|--cfg set type=
```