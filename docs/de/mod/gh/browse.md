---
url: /de/mod/gh/browse.md
---
# x gh browse

GitHub-Quelle im Webbrowser öffnen

## Beispiele

Den Webbrowser verwenden, um das GitHub-Repository des aktuellen Verzeichnisses zu öffnen

```sh
x gh browse
```

Den Webbrowser verwenden, um das GitHub-Repository &lt;owner&gt;/&lt;repo&gt; zu öffnen

```sh
x gh browse --repo <owner>/<repo>
```

Den Webbrowser verwenden, um den Issue &lt;issue-number&gt; im angegebenen GitHub-Repository &lt;owner&gt;/&lt;repo&gt; zu öffnen

```sh
x gh browse --repo <owner>/<repo> <issue-number>
```

## Verwendung

```sh
x gh browse|b <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Issue- oder Pull-Request-Nummer |
