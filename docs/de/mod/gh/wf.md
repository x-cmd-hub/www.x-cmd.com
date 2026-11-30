---
url: /de/mod/gh/wf.md
---
# x gh wf

Kurzform für `x gh action workflow`

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh wf ls](#x-gh-wf-ls) | Interaktive Benutzeroberfläche zur Anzeige von Workflow-Informationen |
| [x gh wf ll](#x-gh-wf-ll) | Workflows eines Repositorys auflisten |
| [x gh wf view](#x-gh-wf-view) | Zusammenfassung der Workflow-Läufe eines Workflows auflisten |
| [x gh wf run](#x-gh-wf-run) | Einen Workflow durch Erzeugen eines workflow_dispatch-Ereignisses ausführen |
| [x gh wf disable](#x-gh-wf-disable) | Einen Workflow deaktivieren |
| [x gh wf enable](#x-gh-wf-enable) | Einen Workflow aktivieren |


### x gh wf ls

Interaktive Benutzeroberfläche zur Anzeige von Workflow-Informationen


- **Verwendung**:

```sh
x gh wf ls
```

### x gh wf ll

Workflows eines Repositorys auflisten


- **Verwendung**:

```sh
x gh wf ll
```

### x gh wf view

Zusammenfassung der Workflow-Läufe eines Workflows auflisten


- **Verwendung**:

```sh
x gh wf view|v <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Workflow-ID (über `x gh action workflow ls` ermittelbar) |


### x gh wf run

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
x gh wf run|dispatch <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Workflow-&lt;name&gt; oder &lt;relative_file_path&gt; oder .id=&lt;workflow_id&gt; |


### x gh wf disable

Einen Workflow deaktivieren


- **Verwendung**:

```sh
x gh wf disable <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Workflow-ID (über `x gh action workflow ls` ermittelbar) |


### x gh wf enable

Einen Workflow aktivieren


- **Verwendung**:

```sh
x gh wf enable <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Workflow-ID (über `x gh action workflow ls` ermittelbar) |
