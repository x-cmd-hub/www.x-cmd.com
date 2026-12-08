---
url: /pl/mod/theme/feature.md
---
# x theme feature

Zarządzaj funkcjami bieżącego motywu

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x theme feature use](#x-theme-feature-use) | Ustaw globalną funkcję motywu. Jeśli nie określono środowiska terminala, zmieniona zostanie wartość domyślnego środowiska terminala. |
| [x theme feature try](#x-theme-feature-try) | Ustaw funkcję motywu bieżącego środowiska terminala |
| [x theme feature reload](#x-theme-feature-reload) | Przeładuj konfigurację funkcji bieżącego środowiska |
| [x theme feature cat](#x-theme-feature-cat) | Wyświetl globalny plik konfiguracji funkcji |
| [x theme feature get](#x-theme-feature-get) | Pobierz wartość określonej funkcji w bieżącym środowisku |


### x theme feature use

Ustaw globalną funkcję motywu. Jeśli nie określono środowiska terminala, zmieniona zostanie wartość domyślnego środowiska terminala.



::: tip Podczas dostosowywania tematu symboli format symbolu to (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP może być dowolnym pojedynczym znakiem
np. symbol --custom /$/$/%/
:::


- **Przykłady**:

Ustaw globalną funkcję motywu, aby funkcje przejściowe były domyślnie włączone

```sh
x theme feature use transient_enable always
```

Ustaw globalną funkcję motywu, aby funkcje przejściowe były domyślnie wyłączone

```sh
x theme feature use transient_enable never
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x theme feature use transient_enable](#x-theme-feature-use-transient-enable) | Włącz funkcję transient |
| [x theme feature use transient_cwd](#x-theme-feature-use-transient-cwd) | Włącz funkcję transient cwd, w różnych katalogach pojawią się wtedy monity. |
| [x theme feature use transient_time](#x-theme-feature-use-transient-time) | Włącz funkcję transient cwd, w transient ps1 pojawi się wtedy czas |
| [x theme feature use symbol](#x-theme-feature-use-symbol) | Wybierz funkcję symboli |
| [x theme feature use emoji](#x-theme-feature-use-emoji) | Wybierz funkcję emoji |
| [x theme feature use zshplugin](#x-theme-feature-use-zshplugin) | Wczytaj domyślne wtyczki zsh (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature use exectime](#x-theme-feature-use-exectime) | Rejestruj czas wykonania polecenia, tę funkcję obsługuje tylko część motywów |


### x theme feature use transient_enable

Włącz funkcję transient


- **Użycie**:

```sh
x theme feature use transient_enable <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_cwd

Włącz funkcję transient cwd, w różnych katalogach pojawią się wtedy monity.


- **Użycie**:

```sh
x theme feature use transient_cwd <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_time

Włącz funkcję transient cwd, w transient ps1 pojawi się wtedy czas


- **Użycie**:

```sh
x theme feature use transient_time <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use symbol

Wybierz funkcję symboli


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x theme feature use symbol --topic](#x-theme-feature-use-symbol-topic) | Wybierz istniejący temat symboli |
| [x theme feature use symbol --custom](#x-theme-feature-use-symbol-custom) | Własny temat symboli |


### x theme feature use symbol --topic

Wybierz istniejący temat symboli


- **Użycie**:

```sh
x theme feature use symbol --topic|-t <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa tematu<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature use symbol --custom

Własny temat symboli


- **Użycie**:

```sh
x theme feature use symbol --custom|-c <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ciąg symboli |


### x theme feature use emoji

Wybierz funkcję emoji


- **Przykłady**:

Użyj emoji kawy dla bieżącego motywu

```sh
x theme feature try emoji ☕
```

Użyj curl, aby pobrać emoji pogody dla bieżącego motywu

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Użycie**:

```sh
x theme feature use emoji [SUB_COMMAND] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Własne emoji<br>`undefined` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x theme feature use emoji --topic](#x-theme-feature-use-emoji-topic) | Wybierz istniejący temat emoji |


### x theme feature use emoji --topic

Wybierz istniejący temat emoji


- **Użycie**:

```sh
x theme feature use emoji --topic|-t <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa tematu |


### x theme feature use zshplugin

Wczytaj domyślne wtyczki zsh (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Użycie**:

```sh
x theme feature use zshplugin <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use exectime

Rejestruj czas wykonania polecenia, tę funkcję obsługuje tylko część motywów


- **Użycie**:

```sh
x theme feature use exectime <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try

Ustaw funkcję motywu bieżącego środowiska terminala



::: tip Podczas dostosowywania tematu symboli format symbolu to (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP może być dowolnym pojedynczym znakiem
np. symbol --custom /$/$/%/
:::


- **Przykłady**:

Ustaw motyw bieżącego środowiska terminala. Funkcja przejściowa jest domyślnie włączona.

```sh
x theme feature try transient_enable always
```

Ustaw motyw bieżącego środowiska terminala. Funkcja przejściowa jest domyślnie wyłączona.

```sh
x theme feature try transient_enable never
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x theme feature try transient_enable](#x-theme-feature-try-transient-enable) | Włącz funkcję transient |
| [x theme feature try transient_cwd](#x-theme-feature-try-transient-cwd) | Włącz funkcję transient cwd, w różnych katalogach pojawią się wtedy monity. |
| [x theme feature try transient_time](#x-theme-feature-try-transient-time) | Włącz funkcję transient cwd, w transient ps1 pojawi się wtedy czas |
| [x theme feature try symbol](#x-theme-feature-try-symbol) | Wybierz funkcję symboli |
| [x theme feature try emoji](#x-theme-feature-try-emoji) | Wybierz funkcję emoji |
| [x theme feature try zshplugin](#x-theme-feature-try-zshplugin) | Wczytaj domyślne wtyczki zsh (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature try exectime](#x-theme-feature-try-exectime) | Rejestruj czas wykonania polecenia, tę funkcję obsługuje tylko część motywów |


### x theme feature try transient_enable

Włącz funkcję transient


- **Użycie**:

```sh
x theme feature try transient_enable <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_cwd

Włącz funkcję transient cwd, w różnych katalogach pojawią się wtedy monity.


- **Użycie**:

```sh
x theme feature try transient_cwd <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_time

Włącz funkcję transient cwd, w transient ps1 pojawi się wtedy czas


- **Użycie**:

```sh
x theme feature try transient_time <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try symbol

Wybierz funkcję symboli


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x theme feature try symbol --topic](#x-theme-feature-try-symbol-topic) | Wybierz istniejący temat symboli |
| [x theme feature try symbol --custom](#x-theme-feature-try-symbol-custom) | Własny temat symboli |


### x theme feature try symbol --topic

Wybierz istniejący temat symboli


- **Użycie**:

```sh
x theme feature try symbol --topic|-t <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa tematu<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature try symbol --custom

Własny temat symboli


- **Użycie**:

```sh
x theme feature try symbol --custom|-c <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ciąg symboli |


### x theme feature try emoji

Wybierz funkcję emoji


- **Przykłady**:

Użyj emoji kawy dla bieżącego motywu

```sh
x theme feature try emoji ☕
```

Użyj curl, aby pobrać emoji pogody dla bieżącego motywu

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Użycie**:

```sh
x theme feature try emoji [SUB_COMMAND] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Własne emoji<br>`undefined` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x theme feature try emoji --topic](#x-theme-feature-try-emoji-topic) | Wybierz istniejący temat emoji |


### x theme feature try emoji --topic

Wybierz istniejący temat emoji


- **Użycie**:

```sh
x theme feature try emoji --topic|-t <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa tematu |


### x theme feature try zshplugin

Wczytaj domyślne wtyczki zsh (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Użycie**:

```sh
x theme feature try zshplugin <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try exectime

Rejestruj czas wykonania polecenia, tę funkcję obsługuje tylko część motywów


- **Użycie**:

```sh
x theme feature try exectime <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature reload

Przeładuj konfigurację funkcji bieżącego środowiska


- **Użycie**:

```sh
x theme feature reload
```

### x theme feature cat

Wyświetl globalny plik konfiguracji funkcji


- **Użycie**:

```sh
x theme feature cat
```

### x theme feature get

Pobierz wartość określonej funkcji w bieżącym środowisku


- **Użycie**:

```sh
x theme feature get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | funkcja<br>`transient_enable` &#124; `transient_cwd` &#124; `transient_time` &#124; `symbol` &#124; `emoji` ... |
