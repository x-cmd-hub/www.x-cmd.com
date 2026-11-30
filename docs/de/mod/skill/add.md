---
url: /de/mod/skill/add.md
---
# x skill add

Skill zum aktuellen Projekt hinzufügen (installiert standardmäßig nach .agents/skills/ und .claude/skills/)


::: tip Standardmäßig wird in sowohl .agents/skills/ als auch .claude/skills/ installiert.
Nutze --agent, um die Installation auf das Verzeichnis eines bestimmten Agenten zu beschränken.
:::

::: tip Beim Hinzufügen von Skills mit dem Präfix clawhub/ wählt das System anhand der Netzwerkumgebung automatisch eine Datenquelle.
Nutzer in China verwenden den Spiegel von ByteDance/Volcano Engine (cn.clawhub-mirror.com) für besseren Zugriff;

Nutzer außerhalb Chinas verwenden die offizielle OpenCLAW-Plattform (clawhub.ai).

Siehe: https://cn.clawhub-mirror.com/about oder https://clawhub.ai/about
:::


## Beispiele

Beispiel: pptx-Skill hinzufügen (installiert standardmäßig nach .agents/skills/ und .claude/skills/)

```sh
x skill add anthropics/pptx
```

Beispiel: pptx-Skill nur für den claude-code-Agenten hinzufügen

```sh
x skill add anthropics/pptx --agent claude
```

Beispiel: self-improving-agent-Skill von Clawhub hinzufügen

```sh
x skill add clawhub/self-improving-agent
```

Beispiel: mehrere Skills aus einem GitHub-Repo hinzufügen

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

Beispiel: Skill von GitHub hinzufügen, Cache überspringen

```sh
x skill add https://github.com/google-gemini/gemini-skills --no-cache
```

## Verwendung

```sh
x skill add [OPTIONS] [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Quelle (skills oder GitHub-URL) |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--skill-dir` |  | Skills-Verzeichnis angeben |
| `--agent`, `-a` |  | KI-Agententyp angeben (installiert nur in das Verzeichnis dieses Agenten) |
| `--skill`, `-s` |  | Namen der hinzuzufügenden Skill angeben |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--project`, `-p` | Im Projektbereich installieren |
| `--global`, `-g` | Im globalen Bereich installieren |
| `--no-cache` | Cache überspringen, erneuten Download erzwingen |
