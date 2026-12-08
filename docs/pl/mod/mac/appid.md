---
url: /pl/mod/mac/appid.md
---
# x mac appid

Wymień wszystkie aplikacje zainstalowane w katalogu /Applications wraz z ich App ID

## Przykłady

Wymień aplikacje zainstalowane w katalogu /Applications

```sh
x mac appid ls
```

Znajdź App ID dla Dockera Desktop

```sh
x mac appid get Docker.app
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac appid ls](#x-mac-appid-ls) | Wymień App ID wszystkich aplikacji |
| [x mac appid get](#x-mac-appid-get) | Pobierz App ID wskazanej aplikacji |


### x mac appid ls

Wymień App ID wszystkich aplikacji


- **Użycie**:

```sh
x mac appid ls
```

### x mac appid get

Pobierz App ID wskazanej aplikacji


- **Użycie**:

```sh
x mac appid get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa aplikacji |
