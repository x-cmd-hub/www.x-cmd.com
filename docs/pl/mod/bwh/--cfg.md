---
url: /pl/mod/bwh/--cfg.md
---
# x bwh --cfg

Zarządzaj plikiem konfiguracji.


::: warning
Po użyciu polecenia x bwh --cfg load do wczytania zawartości odpowiedniego pliku nie można użyć polecenia x bwh --cfg cat do wyświetlenia zawartości pliku w bieżącym środowisku terminala.
:::


## Przykłady

Ustawia wartość elementu konfiguracji veid w pliku konfiguracji na 1234567, a wartość apikey na private_XXXXXXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXXXXXX
```

Pobiera wartość veid z pliku profilu o nazwie X, a następnie wypisuje ją na stdout

```sh
x bwh --cfg get --profile X veid
```

Pobiera wartość odpowiedniego pola z pliku config yml, następnie przypisuje ją do odpowiedniej zmiennej i wypisuje na stdout

```sh
x bwh --cfg var veid=veid && echo $veid
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x bwh --cfg init](#x-bwh-cfg-init) | Ponownie ustaw wartości VEID i API KEY |
| [x bwh --cfg load](#x-bwh-cfg-load) | Ładuje zmienne wskazujące plik config yml w celu wygenerowania odpowiednich prefiksów, a gdy są puste, używa domyślnego config |
| [x bwh --cfg unload](#x-bwh-cfg-unload) | Zdejmuje zmienne wskazujące odpowiedni prefiks wygenerowany przez plik config yml |
| [x bwh --cfg reload](#x-bwh-cfg-reload) | Ponownie ładuje zmienne wskazujące odpowiedni prefiks wygenerowany przez plik config yml, a gdy są puste, używa domyślnego config |
| [x bwh --cfg isloaded](#x-bwh-cfg-isloaded) | Sprawdza, czy zmienna o określonym prefiksie zmiennej została wczytana |
| [x bwh --cfg current](#x-bwh-cfg-current) | Wyświetl informacje o bieżącym profilu |
| [x bwh --cfg rm](#x-bwh-cfg-rm) | Usuń plik konfiguracji |
| [x bwh --cfg cat](#x-bwh-cfg-cat) | Odczytaj i wyświetl pliki konfiguracji |
| [x bwh --cfg set](#x-bwh-cfg-set) | Ustawia wartości odpowiadające veid i apikey elementom konfiguracji w pliku konfiguracji |
| [x bwh --cfg get](#x-bwh-cfg-get) | Pobiera informacje o konfiguracji z pliku konfiguracji |
| [x bwh --cfg var](#x-bwh-cfg-var) | Ustaw zmienne dla plików konfiguracji |


### x bwh --cfg init

Ponownie ustaw wartości VEID i API KEY


- **Przykłady**:

Ponownie ustaw wartości VEID i API KEY

```sh
x bwh --cfg init <VEID> <API KEY>
```

- **Użycie**:

```sh
x bwh --cfg init <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | veid |
| `#2` | apikey |


### x bwh --cfg load

Ładuje zmienne wskazujące plik config yml w celu wygenerowania odpowiednich prefiksów, a gdy są puste, używa domyślnego config


- **Przykłady**:

Ładuje wskazany plik config yml

```sh
x bwh --cfg load <config yml file>
```

- **Użycie**:

```sh
x bwh --cfg load
```

### x bwh --cfg unload

Zdejmuje zmienne wskazujące odpowiedni prefiks wygenerowany przez plik config yml


- **Przykłady**:

Zdejmuje wskazany plik config yml

```sh
x bwh --cfg unload <config yml file>
```

- **Użycie**:

```sh
x bwh --cfg unload
```

### x bwh --cfg reload

Ponownie ładuje zmienne wskazujące odpowiedni prefiks wygenerowany przez plik config yml, a gdy są puste, używa domyślnego config


- **Przykłady**:

Ponownie ładuje wskazany plik config yml

```sh
x bwh --cfg reload <config yml file>
```

- **Użycie**:

```sh
x bwh --cfg reload
```

### x bwh --cfg isloaded

Sprawdza, czy zmienna o określonym prefiksie zmiennej została wczytana


- **Użycie**:

```sh
x bwh --cfg isloaded
```

### x bwh --cfg current

Wyświetl informacje o bieżącym profilu


- **Użycie**:

```sh
x bwh --cfg current
```

### x bwh --cfg rm

Usuń plik konfiguracji


- **Przykłady**:

Usuń informacje o profilu o nazwie test

```sh
x bwh --cfg rm --profile test
```

- **Użycie**:

```sh
x bwh --cfg rm <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg cat

Odczytaj i wyświetl pliki konfiguracji


- **Przykłady**:

Odczytuje i wyświetla zawartość pliku konfiguracji demo_config.yml

```sh
x bwh --cfg cat --config demo_config.yml
```

- **Użycie**:

```sh
x bwh --cfg cat
```

### x bwh --cfg set

Ustawia wartości odpowiadające veid i apikey elementom konfiguracji w pliku konfiguracji


- **Przykłady**:

Ustawia wartość elementu konfiguracji veid w pliku konfiguracji na 1234567, a wartość apikey na private_XXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXX
```

- **Użycie**:

```sh
x bwh --cfg set <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg get

Pobiera informacje o konfiguracji z pliku konfiguracji


- **Przykłady**:

Pobiera wartość veid, której nazwa profilu to test

```sh
x bwh --cfg get --profile test veid
```

- **Użycie**:

```sh
x bwh --cfg get <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg var

Ustaw zmienne dla plików konfiguracji


- **Przykłady**:

Ustawia wartość zmiennej profilu veid na wartość veid i wypisuje wartość veid na standardowe wyjście

```sh
x bwh --cfg var veid=veid && echo $veid
```

- **Użycie**:

```sh
x bwh --cfg var <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` |  |
