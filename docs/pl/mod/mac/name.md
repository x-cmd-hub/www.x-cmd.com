---
url: /pl/mod/mac/name.md
---
# x mac name

Zarządzanie nazwami urządzeń

## Przykłady

Pobierz bieżące informacje o nazwie urządzenia macOS

```sh
x mac name get
```

Ustaw nazwę urządzenia na "MyMac"

```sh
x mac name set MyMac
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac name get](#x-mac-name-get) | Pobierz bieżące informacje o nazwie hosta, w tym nazwę komputera, hosta i lokalnego hosta |
| [x mac name set](#x-mac-name-set) | Ustaw nazwę urządzenia macOS, stosowaną do nazwy komputera, nazwy hosta, nazwy lokalnego hosta i nazwy NetBIOS |


### x mac name get

Pobierz bieżące informacje o nazwie hosta, w tym nazwę komputera, hosta i lokalnego hosta


- **Użycie**:

```sh
x mac name get
```

### x mac name set

Ustaw nazwę urządzenia macOS, stosowaną do nazwy komputera, nazwy hosta, nazwy lokalnego hosta i nazwy NetBIOS


- **Użycie**:

```sh
x mac name set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nowa nazwa do ustawienia |
