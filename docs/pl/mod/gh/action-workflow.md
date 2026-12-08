---
url: /pl/mod/gh/action-workflow.md
---
# x gh action workflow

Zarządzanie przepływami pracy

## Przykłady

Wypisz przepływy pracy w repozytorium

```sh
x gh action workflow ls --repo <owner/repo>
```

Wypisz podsumowanie uruchomień przepływu pracy

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

Uruchom przepływ pracy przez utworzenie zdarzenia workflow_dispatch

```sh
x gh action workflow dispatch --repo <owner/repo> <workflow_id>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh action workflow ls](#x-gh-action-workflow-ls) | Interaktywny interfejs wyświetlania informacji o przepływie pracy |
| [x gh action workflow ll](#x-gh-action-workflow-ll) | Wypisz przepływy pracy w repozytorium |
| [x gh action workflow view](#x-gh-action-workflow-view) | Wypisz podsumowanie uruchomień przepływu pracy |
| [x gh action workflow run](#x-gh-action-workflow-run) | Uruchom przepływ pracy, tworząc zdarzenie workflow_dispatch |
| [x gh action workflow disable](#x-gh-action-workflow-disable) | Wyłącz przepływ pracy |
| [x gh action workflow enable](#x-gh-action-workflow-enable) | Włącz przepływ pracy |


### x gh action workflow ls

Interaktywny interfejs wyświetlania informacji o przepływie pracy


- **Użycie**:

```sh
x gh action workflow ls
```

### x gh action workflow ll

Wypisz przepływy pracy w repozytorium


- **Użycie**:

```sh
x gh action workflow ll
```

### x gh action workflow view

Wypisz podsumowanie uruchomień przepływu pracy


- **Użycie**:

```sh
x gh action workflow view|v <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przepływu pracy (uzyskaj przez `x gh action workflow ls`) |


### x gh action workflow run

Uruchom przepływ pracy, tworząc zdarzenie workflow_dispatch


- **Przykłady**:

Uruchom przepływ pracy &lt;workflow_name to Lint&gt;, tworząc zdarzenie workflow_dispatch

```sh
x gh action workflow run --repo <owner/repo> Lint
```

Uruchom zdarzenie workflow_dispatch z &lt;pliku zdalnego .github/workflows/lint.yml&gt; i użyj parametrów klucz-wartość

```sh
x gh action workflow run --repo <owner/repo> -f name=x-cmd -f msg=hello lint.yml
x gh action workflow run --repo <owner/repo> --inputs '{"name":"x-cmd","msg":"hello"}' lint.yml

```

Uruchom zdarzenie workflow_dispatch i użyj parametrów klucz-wartość ze standardowego wejścia

```sh
echo '{"name":"x-cmd"}' | x gh action workflow run --repo <owner/repo> --inputs - .id=<workflow_id>
```

- **Użycie**:

```sh
x gh action workflow run|dispatch <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;name&gt; przepływu pracy lub &lt;relative_file_path&gt; lub .id=&lt;workflow_id&gt; |


### x gh action workflow disable

Wyłącz przepływ pracy


- **Użycie**:

```sh
x gh action workflow disable <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przepływu pracy (uzyskaj przez `x gh action workflow ls`) |


### x gh action workflow enable

Włącz przepływ pracy


- **Użycie**:

```sh
x gh action workflow enable <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przepływu pracy (uzyskaj przez `x gh action workflow ls`) |
