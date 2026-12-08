---
url: /pl/mod/webtop/container.md
---
# x webtop container

Zarządzanie kontenerem webtop

## Przykłady

Utwórz kontener z systemem pulpitu ubuntu-kde z obrazu webtop

```sh
x webtop container run ubuntu-kde
```

Wypisz wszystkie kontenery webtop

```sh
x webtop container ps
```

Zaloguj się do kontenera x-webtop-40000 i otwórz sesję bash

```sh
x webtop container bash x-webtop-40000
```

Zatrzymaj kontener x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Wymuś usunięcie wszystkich kontenerów webtop

```sh
x webtop container rmfa
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x webtop container rmfa](#x-webtop-container-rmfa) | Wymuś usunięcie wszystkich kontenerów webtop |
| [x webtop container run](#x-webtop-container-run) | Utwórz i uruchom nowy kontener z obrazu webtop |
| [x webtop container ps](#x-webtop-container-ps) | Wypisz wszystkie kontenery webtop |
| [x webtop container stop](#x-webtop-container-stop) | Zatrzymaj kontener webtop |
| [x webtop container restart](#x-webtop-container-restart) | Uruchom ponownie kontener Webtop |
| [x webtop container start](#x-webtop-container-start) | Uruchom zatrzymany kontener Webtop |
| [x webtop container rm](#x-webtop-container-rm) | Usuń kontener webtop |
| [x webtop container pause](#x-webtop-container-pause) | Wstrzymaj wszystkie procesy w kontenerze webtop |
| [x webtop container unpause](#x-webtop-container-unpause) | Wznów procesy w kontenerze webtop |
| [x webtop container bash](#x-webtop-container-bash) | Zaloguj się do kontenera webtop i otwórz sesję bash |
| [x webtop container all](#x-webtop-container-all) | Zarządzaj wszystkimi kontenerami webtop jednym kliknięciem |


### x webtop container rmfa

Wymuś usunięcie wszystkich kontenerów webtop


- **Użycie**:

```sh
x webtop container|c rmfa
```

### x webtop container run

Utwórz i uruchom nowy kontener z obrazu webtop


- **Przykłady**:

Utwórz kontener z systemem pulpitu ubuntu-kde z obrazu webtop

```sh
x webtop container run ubuntu-kde
```

Utwórz kontener ubuntu-kde i ustaw 007 jako sufiks kontenera

```sh
x webtop container run --name 007 ubuntu-kde
```

Utwórz kontener ubuntu-kde i ustaw go na korzystanie z portu 40001

```sh
x webtop container run -p 40001 ubuntu-kde
```

- **Użycie**:

```sh
x webtop container|c run <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | obraz webtop |


### x webtop container ps

Wypisz wszystkie kontenery webtop


- **Użycie**:

```sh
x webtop container|c ps [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--csv` | Wyjście w formacie CSV |


### x webtop container stop

Zatrzymaj kontener webtop


- **Przykłady**:

Zatrzymaj kontener o nazwie x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Zatrzymaj kontener o nazwie sufiksu 40000

```sh
x webtop container stop 40000
```

Zatrzymaj kontener o ID 1c574bbf68f1

```sh
x webtop container stop --id 1c574bbf68f1
```

Zatrzymaj wszystkie kontenery webtop

```sh
x webtop container stop --all
```

- **Użycie**:

```sh
x webtop container|c stop [SUB_COMMAND] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | kontener |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x webtop container stop --all](#x-webtop-container-stop-all) | Zatrzymaj wszystkie kontenery webtop |


### x webtop container stop --all

Zatrzymaj wszystkie kontenery webtop


- **Użycie**:

```sh
x webtop container|c stop --all|-a
```

### x webtop container restart

Uruchom ponownie kontener Webtop


- **Przykłady**:

Uruchom ponownie kontener o nazwie x-webtop-40000

```sh
x webtop container restart x-webtop-40000
```

Uruchom ponownie kontener o nazwie sufiksu 40000

```sh
x webtop container restart 40000
```

Uruchom ponownie kontener o ID 1c574bbf68f1

```sh
x webtop container restart --id 1c574bbf68f1
```

- **Użycie**:

```sh
x webtop container|c restart <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | kontener |


### x webtop container start

Uruchom zatrzymany kontener Webtop


- **Przykłady**:

Uruchom kontener o nazwie x-webtop-40000

```sh
x webtop container start x-webtop-40000
```

Uruchom kontener o nazwie sufiksu 40000

```sh
x webtop container start 40000
```

Uruchom kontener o ID 1c574bbf68f1

```sh
x webtop container start --id 1c574bbf68f1
```

- **Użycie**:

```sh
x webtop container|c start <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | kontener |


### x webtop container rm

Usuń kontener webtop


- **Przykłady**:

Usuń kontener o nazwie x-webtop-40000

```sh
x webtop container rm x-webtop-40000
```

Usuń kontener o nazwie sufiksu 40000

```sh
x webtop container rm 40000
```

Usuń kontener o ID 1c574bbf68f1

```sh
x webtop container rm --id 1c574bbf68f1
```

- **Użycie**:

```sh
x webtop container|c rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | kontener |


### x webtop container pause

Wstrzymaj wszystkie procesy w kontenerze webtop


- **Przykłady**:

Wstrzymaj wszystkie procesy w kontenerze x-webtop-40000

```sh
x webtop container pause x-webtop-40000
```

Wstrzymaj procesy w kontenerze o ID 1c574bbf68f1

```sh
x webtop container pause --id 1c574bbf68f1
```

Wstrzymaj wszystkie procesy w kontenerach webtop

```sh
x webtop container pause --all
```

- **Użycie**:

```sh
x webtop container|c pause [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | kontener |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x webtop container pause --all](#x-webtop-container-pause-all) | wszystkie kontenery webtop |


### x webtop container pause --all

wszystkie kontenery webtop


- **Użycie**:

```sh
x webtop container|c pause --all|-a
```

### x webtop container unpause

Wznów procesy w kontenerze webtop


- **Przykłady**:

Wznów wszystkie procesy w kontenerze x-webtop-40000

```sh
x webtop container unpause x-webtop-40000
```

Wznów procesy w kontenerze o ID 1c574bbf68f1

```sh
x webtop container unpause --id 1c574bbf68f1
```

Wznów wszystkie procesy w kontenerach webtop

```sh
x webtop container unpause --all
```

- **Użycie**:

```sh
x webtop container|c unpause [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | kontener |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x webtop container unpause --all](#x-webtop-container-unpause-all) | wszystkie kontenery webtop |


### x webtop container unpause --all

wszystkie kontenery webtop


- **Użycie**:

```sh
x webtop container|c unpause --all|-a
```

### x webtop container bash

Zaloguj się do kontenera webtop i otwórz sesję bash


- **Przykłady**:

Zaloguj się do kontenera x-webtop-40000 i otwórz sesję bash

```sh
x webtop container bash x-webtop-40000
```

- **Użycie**:

```sh
x webtop container|c bash <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | kontener |


### x webtop container all

Zarządzaj wszystkimi kontenerami webtop jednym kliknięciem


- **Przykłady**:

Zatrzymaj wszystkie kontenery webtop

```sh
x webtop container all stop
```

Uruchom ponownie wszystkie kontenery webtop

```sh
x webtop container all restart
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x webtop container all pause](#x-webtop-container-all-pause) | Zatrzymaj wszystkie procesy w kontenerach webtop |
| [x webtop container all unpause](#x-webtop-container-all-unpause) | Wznów wszystkie procesy w każdym kontenerze webtop |
| [x webtop container all start](#x-webtop-container-all-start) | Uruchom wszystkie kontenery webtop |
| [x webtop container all restart](#x-webtop-container-all-restart) | Uruchom ponownie wszystkie kontenery webtop |
| [x webtop container all stop](#x-webtop-container-all-stop) | Zatrzymaj wszystkie kontenery webtop |


### x webtop container all pause

Zatrzymaj wszystkie procesy w kontenerach webtop


- **Użycie**:

```sh
x webtop container|c all pause
```

### x webtop container all unpause

Wznów wszystkie procesy w każdym kontenerze webtop


- **Użycie**:

```sh
x webtop container|c all unpause
```

### x webtop container all start

Uruchom wszystkie kontenery webtop


- **Użycie**:

```sh
x webtop container|c all start
```

### x webtop container all restart

Uruchom ponownie wszystkie kontenery webtop


- **Użycie**:

```sh
x webtop container|c all restart
```

### x webtop container all stop

Zatrzymaj wszystkie kontenery webtop


- **Użycie**:

```sh
x webtop container|c all stop
```