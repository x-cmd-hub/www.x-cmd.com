---
url: /pl/mod/termux/prop.md
---
# x termux prop

Wyświetla szczegółowe informacje o właściwościach systemu Termux (niemal tysiąc pozycji), uporządkowane na podstawie wyjścia polecenia getprop.

## Przykłady

Wyświetl informacje o właściwościach Termux, odpowiednik -&gt; x termux pp ls

```sh
x termux pp
```

Wyświetla wszystkie informacje o właściwościach Termux i filtruje określoną właściwość za pomocą grep.

```sh
x termux pp | grep <property>
```

Wyświetla wszystkie informacje o właściwościach Termux i filtruje właściwości zaczynające się od "sms" za pomocą wyrażenia regularnego, odpowiednik -&gt; x termux pp ls ^sms

```sh
x termux pp ^sms
```

Wyświetla wszystkie informacje o właściwościach Termux w formacie JSON i filtruje właściwości zaczynające się od "sms" za pomocą wyrażenia regularnego, odpowiednik -&gt; x termux pp ls -j ^sms

```sh
x termux pp -j ^sms
```

Pobiera informacje o określonej właściwości Termux - gsm.sim.operator.alpha, odpowiednik -&gt; getprop gsm.sim.operator.alpha

```sh
x termux pp get gsm.sim.operator.alpha
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x termux prop ls](#x-termux-prop-ls) | Wyświetla wszystkie informacje o właściwościach Termux -&gt; To jest domyślna podkomenda x termux pp. |
| [x termux prop get](#x-termux-prop-get) | Pobiera informacje o określonej właściwości Termux, odpowiednik polecenia getprop. Użytkownicy mogą po prostu wywołać getprop bezpośrednio. |


### x termux prop ls

Wyświetla wszystkie informacje o właściwościach Termux -&gt; To jest domyślna podkomenda x termux pp.


- **Przykłady**:

Wyświetla wszystkie informacje o właściwościach Termux w formacie JSON.

```sh
x termux pp ls -j
```

- **Użycie**:

```sh
x termux prop|pp ls [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Wyrażenie regularne używane do filtrowania informacji o właściwościach Termux. |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-j`, `--json` | Wyświetla wszystkie informacje o właściwościach Termux w formacie JSON. |
| `-y`, `--yml` | Wyświetla wszystkie informacje o właściwościach Termux w formacie YAML. |


### x termux prop get

Pobiera informacje o określonej właściwości Termux, odpowiednik polecenia getprop. Użytkownicy mogą po prostu wywołać getprop bezpośrednio.


- **Użycie**:

```sh
x termux prop|pp get
```