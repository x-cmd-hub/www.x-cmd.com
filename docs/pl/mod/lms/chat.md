---
url: /pl/mod/lms/chat.md
---
# x lms chat

Czatuj z LM Studio

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x lms chat request](#x-lms-chat-request) | Wyślij żądanie |


### x lms chat request

Wyślij żądanie


- **Użycie**:

```sh
x lms chat request [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | Treść parametrów zostanie połączona spacjami i wysłana do AI jako pytanie |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--temperature`, `-t` |  | Steruje różnorodnością wyników generowanych przez model, wartość musi być większa lub równa 0; im wyższa temperatura, tym bardziej losowy będzie model |
| `--seed` |  | Steruje powtarzalnością zadania. Przekazanie tego samego ziarna i tych samych parametrów zadania powinno dać te same wyniki, ale w rzadkich przypadkach mogą się różnić. Jeśli nie podano ziarna, zostanie wygenerowane. |
| `--maxtoken` |  | Steruje maksymalną długością odpowiedzi modelu w tokenach |
| `--jina` |  | Przez jina reader wyślij zawartość strony internetowej jako kontekst do AI |
| `--ddgo` |  | Wyślij zawartość wyszukiwania ddgo jako kontekst do AI |
| `--tldr` |  | Wyślij zawartość tldr jako kontekst do AI |
| `--eval` |  | Wyślij wyniki wykonania polecenia jako kontekst do AI |
| `-e` |  | Wyślij wartość zmiennej jako kontekst do AI |
| `--file`, `-f` |  | Wyślij zawartość pliku jako kontekst do AI |
| `--kv` |  | Wyślij pary klucz-wartość jako kontekst do AI |
| `--session` |  | Określ wartość sesji |
| `--minion` |  | Określ plik minion |
| `--history`, `-n` |  | Określ liczbę wpisów historii przekazywanych jako kontekst |
| `--model` |  | Określ model AI |
| `-p`, `--pipe` |  | Określ, czy należy pobrać zawartość z potoku |
| `--tool`, `--allowed-tools` |  | Lista nazw dozwolonych narzędzi oddzielonych przecinkami (np. "writefile,writefile,shcmd") |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-P`, `--nopipe` | Określ, aby nie pobierać zawartości z potoku |
| `-c` | Potwierdź przed wysłaniem treści żądania do AI |
| `--edit` | Edytuj treść żądania w terminalu |
| `--question` | Treść żądania |
| `--reasoning` | Pokaż proces rozumowania AI |
| `--no-reasoning` | Nie pokazuj procesu rozumowania AI, domyślnie włączone |
| `--stream` | Używaj wyjścia strumieniowego, domyślnie włączone |
| `--no-stream` | Nie używaj wyjścia strumieniowego |
| `--require-question` | Zabranij pustej treści żądania |
| `--start-with-repl` | Uruchom w trybie REPL przed wysłaniem żądania |
| `--end-with-repl` | Uruchom w trybie REPL po wysłaniu żądania (domyślne zachowanie w trybie interaktywnym) |
| `--start-without-repl` | Uruchom bez trybu REPL przed wysłaniem żądania |
| `--end-without-repl` | Zakończ bez trybu REPL po wysłaniu żądania |
| `--without-repl` | Nie uruchamiaj trybu REPL |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x lms chat request request](#x-lms-chat-request-request) |  |


### x lms chat request request




- **Użycie**:

```sh
x lms chat request request
```