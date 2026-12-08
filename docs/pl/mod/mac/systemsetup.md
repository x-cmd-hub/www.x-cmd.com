---
url: /pl/mod/mac/systemsetup.md
---
# x mac systemsetup

Ustawienia systemowe

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac systemsetup report](#x-mac-systemsetup-report) | Wyświetl raport ustawień systemu, zawierający bieżącą strefę czasową, dysk startowy, stan dostępu zdalnego i nie tylko |
| [x mac systemsetup time](#x-mac-systemsetup-time) | Pobierz lub ustaw czas systemowy |
| [x mac systemsetup date](#x-mac-systemsetup-date) | Pobierz lub ustaw datę systemową |
| [x mac systemsetup timezone](#x-mac-systemsetup-timezone) | Pobierz lub ustaw bieżącą strefę czasową |
| [x mac systemsetup startupdisk](#x-mac-systemsetup-startupdisk) | Pobierz lub ustaw dysk startowy |
| [x mac systemsetup attr](#x-mac-systemsetup-attr) | Pytaj o właściwości systemu lub je ustawiaj |


### x mac systemsetup report

Wyświetl raport ustawień systemu, zawierający bieżącą strefę czasową, dysk startowy, stan dostępu zdalnego i nie tylko


- **Użycie**:

```sh
x mac systemsetup|ss report
```

### x mac systemsetup time

Pobierz lub ustaw czas systemowy


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mac systemsetup time get](#x-mac-systemsetup-time-get) | Pobierz czas systemowy |
| [x mac systemsetup time set](#x-mac-systemsetup-time-set) | Ustaw czas systemowy |


### x mac systemsetup time get

Pobierz czas systemowy


- **Użycie**:

```sh
x mac systemsetup|ss time get
```

### x mac systemsetup time set

Ustaw czas systemowy


- **Użycie**:

```sh
x mac systemsetup|ss time set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Czas (hh:mm:ss) |


### x mac systemsetup date

Pobierz lub ustaw datę systemową


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mac systemsetup date get](#x-mac-systemsetup-date-get) | Pobierz datę systemową |
| [x mac systemsetup date set](#x-mac-systemsetup-date-set) | Ustaw datę systemową |


### x mac systemsetup date get

Pobierz datę systemową


- **Użycie**:

```sh
x mac systemsetup|ss date get
```

### x mac systemsetup date set

Ustaw datę systemową


- **Użycie**:

```sh
x mac systemsetup|ss date set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Data (mm:dd:yy) |


### x mac systemsetup timezone

Pobierz lub ustaw bieżącą strefę czasową


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mac systemsetup timezone ls](#x-mac-systemsetup-timezone-ls) | Wymień strefy czasowe obsługiwane przez system |
| [x mac systemsetup timezone get](#x-mac-systemsetup-timezone-get) | Pobierz strefę czasową używaną przez system |
| [x mac systemsetup timezone set](#x-mac-systemsetup-timezone-set) | Ustaw strefę czasową używaną przez system |


### x mac systemsetup timezone ls

Wymień strefy czasowe obsługiwane przez system


- **Użycie**:

```sh
x mac systemsetup|ss timezone|tz ls
```

### x mac systemsetup timezone get

Pobierz strefę czasową używaną przez system


- **Użycie**:

```sh
x mac systemsetup|ss timezone|tz get
```

### x mac systemsetup timezone set

Ustaw strefę czasową używaną przez system


- **Użycie**:

```sh
x mac systemsetup|ss timezone|tz set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strefa czasowa |


### x mac systemsetup startupdisk

Pobierz lub ustaw dysk startowy


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mac systemsetup startupdisk ls](#x-mac-systemsetup-startupdisk-ls) | Wymień wszystkie dostępne dyski startowe |
| [x mac systemsetup startupdisk get](#x-mac-systemsetup-startupdisk-get) | Pobierz ścieżkę dysku startowego używanego przez system |
| [x mac systemsetup startupdisk set](#x-mac-systemsetup-startupdisk-set) | Ustaw ścieżkę dysku startowego używanego przez system |


### x mac systemsetup startupdisk ls

Wymień wszystkie dostępne dyski startowe


- **Użycie**:

```sh
x mac systemsetup|ss startupdisk|sdisk ls
```

### x mac systemsetup startupdisk get

Pobierz ścieżkę dysku startowego używanego przez system


- **Użycie**:

```sh
x mac systemsetup|ss startupdisk|sdisk get
```

### x mac systemsetup startupdisk set

Ustaw ścieżkę dysku startowego używanego przez system


- **Użycie**:

```sh
x mac systemsetup|ss startupdisk|sdisk set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka dysku startowego |


### x mac systemsetup attr

Pytaj o właściwości systemu lub je ustawiaj


- **Przykłady**:

Pobierz czas bezczynności komputera przed przejściem w tryb uśpienia

```sh
x mac ss attr sleep
```

Ustaw czas bezczynności przed przejściem komputera w tryb uśpienia na 2 minuty

```sh
x mac ss attr sleep 2
```

- **Użycie**:

```sh
x mac systemsetup|ss attr <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Właściwości systemowe<br>`networktime` &#124; `wakeon-net` &#124; `wakeon-modem` &#124; `restart-freeze` &#124; `restart-powerfailure` ... |
| `#2` | Wartości atrybutów |
