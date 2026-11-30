---
url: /de/mod/gh/action.md
---
# x gh action

GitHub-Actions-Verwaltung

## Beispiele

Die Workflows eines Repositorys auflisten

```sh
x gh action workflow ls --repo <owner/repo>
```

Zusammenfassung der Workflow-Läufe für einen Workflow auflisten

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

Workflow-Läufe in einem Repository auflisten

```sh
x gh action run ls --repo <owner/repo>
```

Artefakt &lt;artifact_id&gt; aus den Artefakten des Repos &lt;owner/repo&gt; in den lokalen Standardpfad herunterladen

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh action workflow](/de/mod/gh/action-workflow.md) | Workflow-Verwaltung |
| [x gh action run](/de/mod/gh/action-run.md) | Laufverwaltung |
| [x gh action artifact](/de/mod/gh/action-artifact.md) | Artefaktverwaltung |
