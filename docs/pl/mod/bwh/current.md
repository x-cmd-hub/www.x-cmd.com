---
url: /pl/mod/bwh/current.md
---
# x bwh current

Wyświetl lub zmień bieżącą konfigurację VPS.

## Przykłady

Ustawia VEID dla bieżącego środowiska.  Określa to, na którym VPS zadziałają kolejne polecenia.

```sh
x bwh current set veid=<new_veid>
```

Wyświetla w konsoli bieżącą konfigurację VPS (ścieżka konfiguracji, nazwa profilu, VEID, klucz API i ustawienia proxy).

```sh
x bwh current print
```

Pobiera ścieżkę do bieżącego pliku konfiguracji VPS i przypisuje ją do zmiennej `x_`.

```sh
`x bwh current get_ config` or `x bwh current config_`
echo "$x_"

```

Pobiera VEID aktualnie wybranej VPS.

```sh
x bwh current getor veid
```

Ustawia klucz API dla bieżącej VPS.

```sh
x bwh current import apikey:=<API KEY>
```

Czyści zmienne konfiguracji bieżącej VPS.

```sh
x bwh current clear
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x bwh current set](#x-bwh-current-set) | Ustaw wartość bieżącego pola VPS, zapisz ją w bieżącym środowisku jako zmienną i ustaw kilka pól naraz |
| [x bwh current ls](#x-bwh-current-ls) | Wypisuje wartości wszystkich pól bieżącego VPS |
| [x bwh current lsi](#x-bwh-current-lsi) | Wypisuje wszystkie pola bieżącego VPS i odpowiadające im zmienne środowiskowe |
| [x bwh current get](#x-bwh-current-get) | Pobiera wartość odpowiedniego pola bieżącego VPS i wypisuje je na stdout |
| [x bwh current get_](#x-bwh-current-get) | Pobiera wartość pola profile odpowiadającego bieżącemu VPS i przypisuje ją do określonej zmiennej `x_` |
| [x bwh current getor](#x-bwh-current-getor) | Pobiera wartość odpowiedniego pola bieżącego VPS, jeśli nie istnieje, używa wartości domyślnej i wypisuje ją na stdout |
| [x bwh current print](#x-bwh-current-print) | Wyświetla informacje o wskazanym parametrze bieżącego VPS |
| [x bwh current import](#x-bwh-current-import) | Pobiera wartość pola odpowiadającego bieżącemu VPS i przypisuje ją do odpowiedniej zmiennej; można przypisać wiele zmiennych naraz |
| [x bwh current clear](#x-bwh-current-clear) | Czyści wskazany plik config yml; jeśli nie podano, używa konfiguracji domyślnej |
| [x bwh current let](#x-bwh-current-let) | TODO |


### x bwh current set

Ustaw wartość bieżącego pola VPS, zapisz ją w bieżącym środowisku jako zmienną i ustaw kilka pól naraz


- **Użycie**:

```sh
x bwh current set
```

### x bwh current ls

Wypisuje wartości wszystkich pól bieżącego VPS


- **Użycie**:

```sh
x bwh current ls
```

### x bwh current lsi

Wypisuje wszystkie pola bieżącego VPS i odpowiadające im zmienne środowiskowe


- **Użycie**:

```sh
x bwh current lsi
```

### x bwh current get

Pobiera wartość odpowiedniego pola bieżącego VPS i wypisuje je na stdout


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x bwh current get veid](#x-bwh-current-get-veid) | Wyświetla VEID bieżącego VPS |
| [x bwh current get apikey](#x-bwh-current-get-apikey) | Wyświetla klucz API bieżącego VPS |
| [x bwh current get config](#x-bwh-current-get-config) | Wyświetla ścieżkę do pliku konfiguracyjnego bieżącego VPS |
| [x bwh current get profile](#x-bwh-current-get-profile) | Wyświetla wartość pola profile name środowiska bieżącego VPS |


### x bwh current get veid

Wyświetla VEID bieżącego VPS


- **Użycie**:

```sh
x bwh current get veid
```

### x bwh current get apikey

Wyświetla klucz API bieżącego VPS


- **Użycie**:

```sh
x bwh current get apikey
```

### x bwh current get config

Wyświetla ścieżkę do pliku konfiguracyjnego bieżącego VPS


- **Użycie**:

```sh
x bwh current get config
```

### x bwh current get profile

Wyświetla wartość pola profile name środowiska bieżącego VPS


- **Użycie**:

```sh
x bwh current get profile
```

### x bwh current get_

Pobiera wartość pola profile odpowiadającego bieżącemu VPS i przypisuje ją do określonej zmiennej `x_`


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x bwh current get_ config](#x-bwh-current-get-config) | Wyświetla ścieżkę do pliku konfiguracyjnego bieżącego VPS |
| [x bwh current get_ profile](#x-bwh-current-get-profile) | Wyświetla wartość pola profile name środowiska bieżącego VPS |
| [x bwh current get_ veid](#x-bwh-current-get-veid) | Wyświetla VEID bieżącego VPS |
| [x bwh current get_ apikey](#x-bwh-current-get-apikey) | Wyświetla klucz API bieżącego VPS |


### x bwh current get_ config

Wyświetla ścieżkę do pliku konfiguracyjnego bieżącego VPS


- **Użycie**:

```sh
x bwh current get_ config
```

### x bwh current get_ profile

Wyświetla wartość pola profile name środowiska bieżącego VPS


- **Użycie**:

```sh
x bwh current get_ profile
```

### x bwh current get_ veid

Wyświetla VEID bieżącego VPS


- **Użycie**:

```sh
x bwh current get_ veid
```

### x bwh current get_ apikey

Wyświetla klucz API bieżącego VPS


- **Użycie**:

```sh
x bwh current get_ apikey
```

### x bwh current getor

Pobiera wartość odpowiedniego pola bieżącego VPS, jeśli nie istnieje, używa wartości domyślnej i wypisuje ją na stdout


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x bwh current getor veid](#x-bwh-current-getor-veid) | Pobiera wartość pola VEID bieżącego VPS i wypisuje ją na stdout |
| [x bwh current getor apikey](#x-bwh-current-getor-apikey) | Pobiera wartość pola API Key bieżącego VPS i wypisuje ją na stdout |
| [x bwh current getor config](#x-bwh-current-getor-config) | Pobiera ścieżkę do pliku konfiguracyjnego bieżącego VPS i wypisuje ją na stdout |
| [x bwh current getor profile](#x-bwh-current-getor-profile) | Pobiera wartość pola name pliku konfiguracyjnego środowiska bieżącego VPS i wypisuje ją na stdout |


### x bwh current getor veid

Pobiera wartość pola VEID bieżącego VPS i wypisuje ją na stdout


- **Użycie**:

```sh
x bwh current getor veid
```

### x bwh current getor apikey

Pobiera wartość pola API Key bieżącego VPS i wypisuje ją na stdout


- **Użycie**:

```sh
x bwh current getor apikey
```

### x bwh current getor config

Pobiera ścieżkę do pliku konfiguracyjnego bieżącego VPS i wypisuje ją na stdout


- **Użycie**:

```sh
x bwh current getor config
```

### x bwh current getor profile

Pobiera wartość pola name pliku konfiguracyjnego środowiska bieżącego VPS i wypisuje ją na stdout


- **Użycie**:

```sh
x bwh current getor profile
```

### x bwh current print

Wyświetla informacje o wskazanym parametrze bieżącego VPS


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x bwh current print config](#x-bwh-current-print-config) | Bieżący plik z informacjami o konfiguracji VPS |
| [x bwh current print profile](#x-bwh-current-print-profile) | Profil bieżącego środowiska VPS |
| [x bwh current print veid](#x-bwh-current-print-veid) | Wyświetla VEID bieżącego VPS |
| [x bwh current print apikey](#x-bwh-current-print-apikey) | Wyświetla klucz API bieżącego VPS |
| [x bwh current print proxy](#x-bwh-current-print-proxy) | Wyświetla informacje o proxy bieżącego VPS |


### x bwh current print config

Bieżący plik z informacjami o konfiguracji VPS


- **Użycie**:

```sh
x bwh current print config
```

### x bwh current print profile

Profil bieżącego środowiska VPS


- **Użycie**:

```sh
x bwh current print profile
```

### x bwh current print veid

Wyświetla VEID bieżącego VPS


- **Użycie**:

```sh
x bwh current print veid
```

### x bwh current print apikey

Wyświetla klucz API bieżącego VPS


- **Użycie**:

```sh
x bwh current print apikey
```

### x bwh current print proxy

Wyświetla informacje o proxy bieżącego VPS


- **Użycie**:

```sh
x bwh current print proxy
```

### x bwh current import

Pobiera wartość pola odpowiadającego bieżącemu VPS i przypisuje ją do odpowiedniej zmiennej; można przypisać wiele zmiennych naraz


- **Użycie**:

```sh
x bwh current import
```

### x bwh current clear

Czyści wskazany plik config yml; jeśli nie podano, używa konfiguracji domyślnej


- **Użycie**:

```sh
x bwh current clear
```

### x bwh current let

TODO


- **Użycie**:

```sh
x bwh current let
```