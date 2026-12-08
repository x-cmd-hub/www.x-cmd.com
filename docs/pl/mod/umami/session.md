---
url: /pl/mod/umami/session.md
---
# x umami session

Operacje związane z sesją

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x umami session stat](#x-umami-session-stat) | Pobierz statystyki sesji witryny |


### x umami session stat

Pobierz statystyki sesji witryny


- **Przykłady**:

Pobierz statystyki sesji (domyślnie tabela interaktywna)

```sh
x umami session stat x-cmd
```

Pobierz statystyki sesji w formacie JSON

```sh
x umami session stat x-cmd --json
```

Pobierz statystyki sesji w zakresie czasu

```sh
x umami session stat x-cmd --startAt 0 --endAt 9999999999999
```

Filtruj statystyki sesji według kraju

```sh
x umami session stat x-cmd --country CN
```

Filtruj statystyki sesji według systemu operacyjnego

```sh
x umami session stat x-cmd --os linux
```

Filtruj statystyki sesji według przeglądarki

```sh
x umami session stat x-cmd --browser chrome
```

Filtruj statystyki sesji według urządzenia

```sh
x umami session stat x-cmd --device mobile
```

Filtruj statystyki sesji według URL

```sh
x umami session stat x-cmd --url /page
```

Filtruj statystyki sesji według źródła odesłania

```sh
x umami session stat x-cmd --referrer google.com
```

- **Użycie**:

```sh
x umami session stat <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | witryna &lt;name&gt; lub .id=&lt;websiteId&gt; |
