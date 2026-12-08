---
url: /pl/mod/webtop/image.md
---
# x webtop image

Zarządzanie obrazem webtop

## Przykłady

Wypisz wszystkie lokalne obrazy webtop

```sh
x webtop img ls
```

Pobierz obraz Ubuntu KDE dla webtop

```sh
x webtop img pull ubuntu-kde
```

Usuń obraz ubuntu-kde dla webtop

```sh
x webtop img rm ubuntu-kde
```

Ten skrypt służy do dopracowania obrazu ubuntu-kde. Dopracowany obraz będzie oznaczony sufiksem "custom".

```sh
x webtop img refit --script <shel script> ubuntu-kde custom
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x webtop image ls](#x-webtop-image-ls) | Wyświetl obrazy webtop |
| [x webtop image pull](#x-webtop-image-pull) | Pobierz obraz webtop |
| [x webtop image rm](#x-webtop-image-rm) | Usuń obraz webtop |
| [x webtop image refit](#x-webtop-image-refit) | Obraz webtop wymagał korekt, na przykład instalacji określonych czcionek |


### x webtop image ls

Wyświetl obrazy webtop


- **Użycie**:

```sh
x webtop image|img ls
```

### x webtop image pull

Pobierz obraz webtop


- **Przykłady**:

Pobierz obraz Ubuntu KDE dla webtop

```sh
x webtop image pull ubuntu-kde
```

- **Użycie**:

```sh
x webtop image|img pull <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | obraz webtop |


### x webtop image rm

Usuń obraz webtop


- **Przykłady**:

Usuń obraz ubuntu-kde dla webtop

```sh
x webtop image rm ubuntu-kde
```

- **Użycie**:

```sh
x webtop image|img rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | obraz webtop |


### x webtop image refit

Obraz webtop wymagał korekt, na przykład instalacji określonych czcionek


- **Przykłady**:

Skrypt agent.sh został użyty do korekty obrazu ubuntu-kde, a powstały obraz został oznaczony sufiksem "agent" w celu identyfikacji

```sh
x webtop image refit --script "$___X_CMD_ROOT_MOD/webtop/lib/image/agent.sh" ubuntu-kde agent
```

- **Użycie**:

```sh
x webtop image|img refit <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | obraz webtop |
| `#2` | Własne identyfikatory |
