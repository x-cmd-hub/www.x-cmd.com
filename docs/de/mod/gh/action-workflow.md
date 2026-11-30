---
url: /de/mod/gh/action-workflow.md
---
# x gh action workflow

Workflow-Verwaltung

## Beispiele

Die Workflows eines Repositorys auflisten

```sh
x gh action workflow ls --repo <owner/repo>
```

Zusammenfassung der Workflow-Läufe für einen Workflow auflisten

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

Einen Workflow durch Erzeugen eines workflow_dispatch-Ereignisses ausführen

```sh
x gh action workflow dispatch --repo <owner/repo> <workflow_id>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh action workflow ls](#x-gh-action-workflow-ls) | Interaktive Benutzeroberfläche zur Anzeige von Workflow-Informationen |
| [x gh action workflow ll](#x-gh-action-workflow-ll) | Workflows eines Repositorys auflisten |
| [x gh action workflow view](#x-gh-action-workflow-view) | Zusammenfassung der Workflow-Läufe eines Workflows auflisten |
| [x gh action workflow run](#x-gh-action-workflow-run) | Einen Workflow durch Erzeugen eines workflow_dispatch-Ereignisses ausführen |
| [x gh action workflow disable](#x-gh-action-workflow-disable) | Einen Workflow deaktivieren |
| [x gh action workflow enable](#x-gh-action-workflow-enable) | Einen Workflow aktivieren |


### x gh action workflow ls

Interaktive Benutzeroberfläche zur Anzeige von Workflow-Informationen


- **Verwendung**:

```sh
x gh action workflow ls
```

### x gh action workflow ll

Workflows eines Repositorys auflisten


- **Verwendung**:

```sh
x gh action workflow ll
```

### x gh action workflow view

Zusammenfassung der Workflow-Läufe eines Workflows auflisten


- **Verwendung**:

```sh
x gh action workflow view|v <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Workflow-ID (über `x gh action workflow ls` ermittelbar) |


### x gh action workflow run

Einen Workflow durch Erzeugen eines workflow_dispatch-Ereignisses ausführen


- **Beispiele**:

Den Workflow &lt;workflow_name ist Lint&gt; durch Erzeugen eines workflow_dispatch-Ereignisses ausführen

```sh
x gh action workflow run --repo <owner/repo> Lint
```

Workflow über das workflow_dispatch-Ereignis &lt;remote Datei .github/workflows/lint.yml&gt; ausführen und Schlüssel-Wert-Parameter übergeben

```sh
x gh action workflow run --repo <owner/repo> -f name=x-cmd -f msg=hello lint.yml
x gh action workflow run --repo <owner/repo> --inputs '{"name":"x-cmd","msg":"hello"}' lint.yml

```

Ein workflow_dispatch-Ereignis ausführen und Schlüssel-Wert-Parameter von stdin verwenden

```sh
echo '{"name":"x-cmd"}' | x gh action workflow run --repo <owner/repo> --inputs - .id=<workflow_id>
```

- **Verwendung**:

```sh
x gh action workflow run|dispatch <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Workflow-&lt;name&gt; oder &lt;relative_file_path&gt; oder .id=&lt;workflow_id&gt; |


### x gh action workflow disable

Einen Workflow deaktivieren


- **Verwendung**:

```sh
x gh action workflow disable <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Workflow-ID (über `x gh action workflow ls` ermittelbar) |


### x gh action workflow enable

Einen Workflow aktivieren


- **Verwendung**:

```sh
x gh action workflow enable <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Workflow-ID (über `x gh action workflow ls` ermittelbar) |
