---
url: /pl/mod/gh/wf.md
---
# x gh wf

skrót dla `x gh action workflow`

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh wf ls](#x-gh-wf-ls) | Interaktywny interfejs wyświetlania informacji o przepływie pracy |
| [x gh wf ll](#x-gh-wf-ll) | Wypisz przepływy pracy w repozytorium |
| [x gh wf view](#x-gh-wf-view) | Wypisz podsumowanie uruchomień przepływu pracy |
| [x gh wf run](#x-gh-wf-run) | Uruchom przepływ pracy, tworząc zdarzenie workflow_dispatch |
| [x gh wf disable](#x-gh-wf-disable) | Wyłącz przepływ pracy |
| [x gh wf enable](#x-gh-wf-enable) | Włącz przepływ pracy |


### x gh wf ls

Interaktywny interfejs wyświetlania informacji o przepływie pracy


- **Użycie**:

```sh
x gh wf ls
```

### x gh wf ll

Wypisz przepływy pracy w repozytorium


- **Użycie**:

```sh
x gh wf ll
```

### x gh wf view

Wypisz podsumowanie uruchomień przepływu pracy


- **Użycie**:

```sh
x gh wf view|v <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przepływu pracy (uzyskaj przez `x gh action workflow ls`) |


### x gh wf run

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
x gh wf run|dispatch <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;name&gt; przepływu pracy lub &lt;relative_file_path&gt; lub .id=&lt;workflow_id&gt; |


### x gh wf disable

Wyłącz przepływ pracy


- **Użycie**:

```sh
x gh wf disable <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przepływu pracy (uzyskaj przez `x gh action workflow ls`) |


### x gh wf enable

Włącz przepływ pracy


- **Użycie**:

```sh
x gh wf enable <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID przepływu pracy (uzyskaj przez `x gh action workflow ls`) |
