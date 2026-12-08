---
url: /pl/mod/gh/action.md
---
# x gh action

zarządzanie GitHub Actions

## Przykłady

Wypisz przepływy pracy w repozytorium

```sh
x gh action workflow ls --repo <owner/repo>
```

Wypisz podsumowanie uruchomień przepływu pracy

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

Wypisz uruchomienia przepływów pracy w repozytorium

```sh
x gh action run ls --repo <owner/repo>
```

Pobierz artefakt &lt;artifact_id&gt; z artefaktów repozytorium &lt;owner/repo&gt; do domyślnej ścieżki lokalnej

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh action workflow](/pl/mod/gh/action-workflow.md) | Zarządzanie przepływami pracy |
| [x gh action run](/pl/mod/gh/action-run.md) | Zarządzanie uruchomieniami |
| [x gh action artifact](/pl/mod/gh/action-artifact.md) | Zarządzanie artefaktami |
