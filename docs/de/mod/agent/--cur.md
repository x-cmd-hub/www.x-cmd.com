---
url: /de/mod/agent/--cur.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cur

Temporäre Konfiguration (nur für die aktuelle Shell-Sitzung, wird nicht in Datei geschrieben)


::: info `--cur` wechselt die KI-Tools nur für die aktuelle Terminalsitzung vorübergehend.
Es überschreibt --cfg, ohne die gespeicherten Standardeinstellungen zu ändern.

Beispiel: `x agent --cur set zero_harness=codex` und dann `x agent request "test"` — verwendet codex, ohne die Standardeinstellungen zu ändern
:::


## Beispiele

Beispiel: Vorübergehend zu kimi-cli wechseln (nur aktuelles Terminal)

```sh
x agent --cur set zero_harness=kimi-cli
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x agent --cur set](#x-agent-cur-set) | Temporäre Konfigurationswerte festlegen |


### x agent --cur set

Temporäre Konfigurationswerte festlegen


- **Verwendung**:

```sh
x agent --cur set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `zero_harness=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x agent --cur set zero_harness=](#x-agent-cur-set-zero-harness) | Temporäres Standard-KI-Tool |


### x agent --cur set zero_harness=

Temporäres Standard-KI-Tool


- **Verwendung**:

```sh
x agent --cur set zero_harness=
```