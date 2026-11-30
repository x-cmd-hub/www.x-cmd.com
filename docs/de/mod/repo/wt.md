---
url: /de/mod/repo/wt.md
---
# x repo wt

Worktrees verwalten: anlegen oder anbinden (Standard), explizit anlegen, auflisten (ls), entfernen (rm); eine dünne Hülle auf Worktree-Ebene, führt weder fetch noch merge aus

## Beispiele

Standard: auf feat/auth anlegen oder anbinden (fehlender Branch wird aus HEAD neu erstellt, sonst anbinden)

```sh
x repo wt x-bash/repo feat/auth
```

Worktrees auflisten: bare + Standard-wt + zusätzliche

```sh
x repo wt ls x-bash/repo
```

Sauberes Entfernen per git worktree remove; niemals direkt rm -rf ausführen

```sh
x repo wt rm x-bash/repo feat/auth
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x repo wt create](#x-repo-wt-create) | Einen Worktree für &lt;id&gt; auf &lt;branch&gt; anlegen (explizite Form); entspricht dem Standard x repo wt &lt;id&gt; &lt;branch&gt; |
| [x repo wt ls](#x-repo-wt-ls) | Alle Worktrees von &lt;id&gt; auflisten (bare + Standard-wt + zusätzliche; das bare selbst erscheint nicht in git worktree list) |
| [x repo wt rm](#x-repo-wt-rm) | Sauberes Entfernen des Worktrees für &lt;branch&gt; auf &lt;id&gt;; nutzt git worktree remove und synchronisiert das worktrees/-Register des bare; niemals direkt rm -rf ausführen |


### x repo wt create

Einen Worktree für &lt;id&gt; auf &lt;branch&gt; anlegen (explizite Form); entspricht dem Standard x repo wt &lt;id&gt; &lt;branch&gt;


- **Verwendung**:

```sh
x repo wt create [FLAGS] <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository-id; akzeptiert eine unscharfe Abfrage mit führendem / |
| `#2` | Branch, auf dem der Worktree angelegt oder angebunden wird; falls nicht vorhanden aus HEAD erstellt, sonst angehängt |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-h` | Hilfe zu create anzeigen |


### x repo wt ls

Alle Worktrees von &lt;id&gt; auflisten (bare + Standard-wt + zusätzliche; das bare selbst erscheint nicht in git worktree list)


- **Verwendung**:

```sh
x repo wt ls [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository-id; akzeptiert eine unscharfe Abfrage mit führendem / |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-h` | Hilfe zu ls anzeigen |


### x repo wt rm

Sauberes Entfernen des Worktrees für &lt;branch&gt; auf &lt;id&gt;; nutzt git worktree remove und synchronisiert das worktrees/-Register des bare; niemals direkt rm -rf ausführen


- **Verwendung**:

```sh
x repo wt rm [FLAGS] <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository-id; akzeptiert eine unscharfe Abfrage mit führendem / |
| `#2` | Name des Branches des zu entfernenden Worktrees; muss zu einem angehängten Worktree passen, sonst meldet git einen Fehler |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-h` | Hilfe zu rm anzeigen |
