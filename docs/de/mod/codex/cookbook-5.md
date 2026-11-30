---
url: /de/mod/codex/cookbook-5.md
---

# `x codex doubao` - Codex ohne ChatGPT-Konto an den Volcano Ark Coding Plan anbinden

`x codex doubao` startet Codex mit dem Volcano Ark Coding Plan: kein ChatGPT-Konto erforderlich, und `~/.codex/config.toml` wird nicht geändert.

## Schnellstart

```bash
x doubao --cfg codingapikey=<dein Coding-Plan-API-Schlüssel>
x codex doubao
```

Noch kein Schlüssel? Abonniere zuerst den [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) und erstelle danach einen Schlüssel auf der [API-Schlüssel-Verwaltung](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey). Der Plan ist nach dem Kauf nutzbar, ohne ein separates Modell oder einen Inferenz-Endpunkt anzulegen. Speichere den Abonnement-Schlüssel des Coding Plans als `codingapikey`, nicht den regulären Pay-as-you-go-`apikey`.

Beim ersten Start installiert x-cmd Codex bei Bedarf automatisch. Gespräche, Befehlsfreigaben und Sandbox-Richtlinien funktionieren wie im nativen Codex.

Wenn der Schlüssel nicht in einer Konfigurationsdatei gespeichert werden soll, kannst du ihn über eine Umgebungsvariable übergeben:

```bash
export DOUBAO_API_KEY="<dein Coding-Plan-API-Schlüssel>"
x codex doubao
```

Für die interaktive Einrichtung rufst du `x doubao init` auf und trägst Schlüssel, Modell und Proxy ein.

Das Standardmodell ist `doubao-seed-evolving`; Anfragen laufen über den speziellen Responses-API-Endpunkt des Coding Plans.

## Modell wechseln

Der Plan bündelt mehrere gängige Programmiermodelle, zwischen denen jederzeit gewechselt werden kann:

| Modell | Einordnung |
|------|------|
| `doubao-seed-evolving` | Standard; Auto-Routing, das pro Aufgabe das passende Modell wählt |
| `doubao-seed-2.1-pro` | Doubao-Flaggschiff fürs Programmieren |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | Leichtgewichtig und schnell, für alltägliche Aufgaben |
| `deepseek-v4-pro` / `deepseek-v4-flash` / `deepseek-v4.1-flash` | DeepSeek-V4-Serie |
| `glm-5.3` / `glm-5.3-flash` | Zhipu-GLM-Serie |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi-Serie |

Der Wechsel erfolgt über die `model`-Einstellung im doubao-Modul:

```bash
x doubao --cfg model=deepseek-v4-pro
```

Der Schlüssel muss nicht erneut eingegeben werden; die Änderung greift beim nächsten Start von `x codex doubao`. Die aktuell gespeicherte Konfiguration lässt sich so anzeigen:

```bash
x doubao --cfg cat
```

## Zusätzliche Argumente an Codex übergeben

Alles, was nach `x codex doubao` kommt, wird unverändert an den Befehl `codex` weitergereicht. Die gewohnten Codex-Optionen funktionieren also weiterhin:

```bash
# Vollautomatik: Nur nachfragen, wenn ein Befehl fehlschlägt
x codex doubao --full-auto

# Eine einzelne Aufgabe nicht-interaktiv ausführen
x codex doubao exec "Ergänze Unit-Tests für die Hilfsfunktionen in diesem Repository"
```

## Häufige Fragen (FAQ)

:::details Was ist der Volcano Ark Coding Plan? {open}

Ein Abonnement von Volcano Engine: Eine feste Monatsgebühr gewährt ein großes Nutzungskontingent statt Abrechnung pro Token. Der Plan bündelt mehrere gängige Programmiermodelle – Doubao Seed, DeepSeek, GLM und Kimi – hinter einem dedizierten Endpunkt, der das OpenAI-Responses-Protokoll unterstützt, sodass Codex CLI ohne Anpassungen funktioniert.
:::

:::details Warum `codingapikey` und nicht `apikey`? {open}

Volcano Ark kennt zwei unabhängige Schlüsselsätze. `apikey` ist der normale API-Schlüssel für den Pay-as-you-go-Endpunkt `https://ark.cn-beijing.volces.com/api/v3`; `codingapikey` ist der Abonnement-Schlüssel des Coding Plans für den dedizierten Endpunkt `https://ark.cn-beijing.volces.com/api/coding/v3`, dessen Verbrauch vom Plan-Kontingent abgezogen wird. `x codex doubao` liest `codingapikey`; ein normaler Schlüssel führt zu einem Authentifizierungsfehler.
:::

:::details Welches Modell ist voreingestellt und wie wechsle ich? {open}

Voreingestellt ist `doubao-seed-evolving`, das Auto-Modell von Ark, das jede Aufgabe an ein passendes Basismodell weiterleitet. Der Wechsel funktioniert mit `x doubao --cfg model=<Modell>`, zum Beispiel `x doubao --cfg model=deepseek-v4-pro`, und greift beim nächsten Start von `x codex doubao`.
:::

:::details Brauche ich ein ChatGPT-Konto? Funktioniert das direkt aus chinesischen Netzen? {open}

Ein ChatGPT-Konto ist nicht nötig. `x codex doubao` erzwingt beim Start die Authentifizierung per API-Schlüssel, ein Coding-Plan-Schlüssel genügt. Der Endpunkt `ark.cn-beijing.volces.com` läuft in der Peking-Region von Volcano Engine und ist ohne Proxy direkt erreichbar.
:::

:::details Wie behebe ich einen Authentifizierungsfehler? {open}

Zuerst mit `x doubao --cfg cat` prüfen, ob `codingapikey` und `model` korrekt gespeichert sind. Dann sicherstellen, dass zum Konto des Schlüssels ein aktives Coding-Plan-Abonnement gehört – ein normaler Pay-as-you-go-Schlüssel kann den Plan-Endpunkt nicht nutzen. Abschließend prüfen, dass der Endpunkt nicht auf `https://ark.cn-beijing.volces.com/api/v3` geändert wurde, da dieser kein Plan-Kontingent verbraucht.
:::

:::details Was ist der Unterschied zwischen `x codex doubao` und `x codex ds`? {open}

`x codex ds` nutzt die offizielle DeepSeek-API (`api.deepseek.com`), die Abrechnung läuft über das DeepSeek-Konto. `x codex doubao` nutzt den Volcano Ark Coding Plan, dessen Verbrauch vom Abonnement-Kontingent abgezogen wird, und derselbe Plan bietet außerdem GLM, Kimi und weitere Modelle. Beide starten mit `--config`-Übernahmen und beeinflussen einander nicht.
:::

:::details Worin unterscheidet sich das von der manuellen Bearbeitung von `config.toml`? {open}

Beim manuellen Weg in der [offiziellen Anleitung](https://www.volcengine.com/docs/82379/2556056) müssen `model_provider`, `base_url`, `wire_api` und weitere Felder in `~/.codex/config.toml` eingetragen werden. Wer zurück zu ChatGPT oder DeepSeek wechseln will, muss die Datei erneut bearbeiten. `x codex doubao` nutzt `--config`, um Coding-Plan-Endpunkt, Modell und `DOUBAO_API_KEY` nur für diesen Start zu injizieren. Die globale Codex-Konfiguration bleibt unangetastet, und das Vorgehen kann zusammen mit `x codex` und [`x codex ds`](/de/mod/codex/cookbook-2.md) verwendet werden.
:::
