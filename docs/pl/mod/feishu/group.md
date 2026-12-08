---
url: /pl/mod/feishu/group.md
---
# x feishu group

Wypisz grupy Feishu, pobierz informacje o grupie i jej członkach

## Przykłady

Wypisz grupy Feishu

```sh
x feishu group ls
```

Pobierz informacje o wskazanej grupie

```sh
x feishu group info --chatid <chat_id>
```

Wypisz grupy w formacie JSON

```sh
x feishu group ls --json
```

Wypisz członków wskazanej grupy

```sh
x feishu group member ls --chatid <chat_id>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x feishu group ls](#x-feishu-group-ls) | Wypisz grupy Feishu |
| [x feishu group info](#x-feishu-group-info) | Pobierz podstawowe informacje o wskazanej grupie |
| [x feishu group member](#x-feishu-group-member) | Wypisz członków wskazanej grupy |


### x feishu group ls

Wypisz grupy Feishu


- **Przykłady**:

Wypisz wszystkie grupy Feishu

```sh
x feishu group ls
```

Wypisz grupy w formacie JSON

```sh
x feishu group ls --json
```

Sortuj rosnąco według czasu utworzenia

```sh
x feishu group ls --sort ByCreateTimeAsc
```

- **Użycie**:

```sh
x feishu group ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--sort` &lt;type&gt; | Typ sortowania |
| `--page` &lt;size&gt; | Rozmiar strony |
| `--json` | Wyświetl w formacie JSON |


### x feishu group info

Pobierz podstawowe informacje o wskazanej grupie


- **Przykłady**:

Pobierz informacje o wskazanej grupie

```sh
x feishu group info --chatid <chat_id>
```

Pobierz informacje o grupie w formacie JSON

```sh
x feishu group info --chatid <chat_id> --json
```

- **Użycie**:

```sh
x feishu group info [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | chat_id grupy (można uzyskać przez `x feishu group ls`) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyświetl w formacie JSON |


### x feishu group member

Wypisz członków wskazanej grupy


- **Przykłady**:

Wypisz członków wskazanej grupy

```sh
x feishu group member ls --chatid <chat_id>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x feishu group member ls](#x-feishu-group-member-ls) | Wypisz członków wskazanej grupy |


### x feishu group member ls

Wypisz członków wskazanej grupy


- **Przykłady**:

Wypisz członków wskazanego czatu grupowego chat_id

```sh
x feishu group member ls --chatid <chat_id>
```

Wypisz członków grupy w formacie JSON

```sh
x feishu group member ls --chatid <chat_id> --json
```

- **Użycie**:

```sh
x feishu group member ls [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | chat_id grupy (można uzyskać przez `x feishu group ls`) |
| `--page` &lt;size&gt; |  | Rozmiar strony (maks. 100) |
| `--id-type` &lt;type&gt; |  | Typ identyfikatora członka (open_id / union_id / user_id, domyślnie open_id) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyświetl w formacie JSON |
