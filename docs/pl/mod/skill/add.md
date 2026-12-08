---
url: /pl/mod/skill/add.md
---
# x skill add

Dodaj skill do bieżącego projektu (domyślnie instaluje się w .agents/skills/ i .claude/skills/)


::: tip Domyślnie instaluje się w .agents/skills/ i w .claude/skills/.
Użyj --agent, aby ograniczyć instalację do katalogu konkretnego agenta.
:::

::: tip Podczas dodawania skills z prefiksem clawhub/ system automatycznie wybiera źródło danych na podstawie Twojego środowiska sieciowego.
Użytkownicy w Chinach korzystają z lustra ByteDance/Volcano Engine (cn.clawhub-mirror.com) dla lepszej dostępności;

użytkownicy międzynarodowi korzystają z oficjalnej platformy OpenCLAW (clawhub.ai).

Zobacz: https://cn.clawhub-mirror.com/about lub https://clawhub.ai/about
:::


## Przykłady

Przykład: dodaj skill pptx (domyślnie instaluje się w .agents/skills/ i .claude/skills/)

```sh
x skill add anthropics/pptx
```

Przykład: dodaj skill pptx tylko dla agenta claude-code

```sh
x skill add anthropics/pptx --agent claude
```

Przykład: dodaj skill self-improving-agent z Clawhub

```sh
x skill add clawhub/self-improving-agent
```

Przykład: dodaj wiele skills z repozytorium GitHub

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

Przykład: dodaj skill z GitHuba, pomiń pamięć podręczną

```sh
x skill add https://github.com/google-gemini/gemini-skills --no-cache
```

## Użycie

```sh
x skill add [OPTIONS] [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Źródło skill (skills lub URL GitHub) |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--skill-dir` |  | Określ katalog skills |
| `--agent`, `-a` |  | Określ typ agenta AI (instalacja tylko do katalogu tego agenta) |
| `--skill`, `-s` |  | Określ nazwę dodawanej skill |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--project`, `-p` | Zainstaluj w zakresie projektu |
| `--global`, `-g` | Zainstaluj w zakresie globalnym |
| `--no-cache` | Pomiń pamięć podręczną i wymuś ponowne pobranie |
