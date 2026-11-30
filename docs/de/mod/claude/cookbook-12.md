---
url: /de/mod/claude/cookbook-12.md
---

# Claude Code an den Volcano Ark Coding Plan anbinden

Der [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) ist ein Abo für KI-gestützte Programmierung von Volcano Engine, dem Cloud-Anbieter von ByteDance. Eine feste Monatsgebühr deckt ein großes Anfragekontingent ab – offiziell ein Mehrfaches dessen, was Claude Pro enthält – und lässt sich mit gängigen Programmiertools wie Claude Code, Cursor oder Cline nutzen.

`x claude doubao` bringt Endpunkt, Schlüssel und Modell bereits fertig konfiguriert mit. Weder ein Anthropic-Konto noch manuelle Änderungen an `~/.claude/settings.json` sind nötig: Ein einziger Befehl startet Claude Code über den Plan.

## Schnellstart

### Schritt 1: Coding Plan abonnieren und API-Schlüssel erstellen

::::ol
:::li Coding Plan abonnieren
Die Seite [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) öffnen und einen Plan abonnieren (der Lite-Tarif startet zu einem Einführungspreis von 9,90 ¥).
:::

:::li API-Schlüssel erstellen
Auf der [API-Schlüssel-Verwaltung von Volcano Ark](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) einen Schlüssel anlegen. Der Schlüssel muss zu einem Konto gehören, für das der **Coding Plan** aktiviert ist.
:::
::::

### Schritt 2: API-Schlüssel konfigurieren

Der Coding Plan verwendet einen eigenen Konfigurationsschlüssel namens `codingapikey` (getrennt vom nutzungsbasierten `apikey`):

```bash
x doubao --cfg codingapikey=<dein Coding-Plan-API-Schlüssel>
```

Der interaktive Assistent erledigt die gesamte Konfiguration in einem Durchgang:

```bash
x doubao init
```

### Schritt 3: Claude Code starten

```bash
x claude doubao
```

Das war's. Gespräche, Werkzeugaufrufe und Unteragenten laufen fortan über den Volcano Ark Coding Plan, die Bedienung von Claude Code bleibt unverändert.

## Modell wechseln

Der Plan umfasst nicht nur Doubao-Modelle. Ein Abo bietet Zugriff auf mehrere gängige Programmiermodelle:

| Modell | Einordnung |
|------|------|
| `doubao-seed-evolving` | Standard; Auto-Routing, das pro Aufgabe das passende Modell wählt |
| `doubao-seed-2.1-pro` | Doubao-Flaggschiff fürs Programmieren |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | Leichtgewichtig und schnell, für alltägliche Aufgaben |
| `deepseek-v4-pro` / `deepseek-v4-flash` | DeepSeek-V4-Serie |
| `glm-5.3` / `glm-5.3-flash` | Zhipu-GLM-Serie |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi-Serie |

Das Modell im doubao-Modul ändern:

```bash
x doubao --cfg model=deepseek-v4-pro
```

Die Änderung greift beim nächsten Start von `x claude doubao`; der Schlüssel muss nicht erneut eingegeben werden.

## Als Standard festlegen

Soll auch der einfache Befehl `claude` über Volcano Ark laufen, genügt:

```bash
x claude use doubao
```

Die Einstellung wird in `~/.claude/settings.json` abgelegt, danach verwendet jeder Start von Claude Code automatisch den Coding Plan. Zur offiziellen Anthropic-API führt `x claude unuse` zurück.

## Häufige Fragen (FAQ)

### Q: Was ist der Volcano Ark Coding Plan?

Ein Abonnement von Volcano Engine: Eine feste Monatsgebühr gewährt ein großes Nutzungskontingent statt Abrechnung pro Token. Der Plan bündelt mehrere gängige Modelle – Doubao Seed, DeepSeek, GLM und Kimi – hinter einem Anthropic-kompatiblen Endpunkt, sodass Claude Code ohne Anpassungen funktioniert.

### Q: Warum `codingapikey` und nicht `apikey`?

Volcano Ark kennt zwei unabhängige Schlüsselsätze:

- `apikey`: normaler API-Schlüssel für den nutzungsbasierten Endpunkt;
- `codingapikey`: Abonnement-Schlüssel des Coding Plans für den dedizierten Endpunkt `https://ark.cn-beijing.volces.com/api/coding`, dessen Verbrauch vom Plan-Kontingent abgezogen wird.

`x claude doubao` liest `codingapikey`. Ein normaler Schlüssel führt zu einem Authentifizierungsfehler.

### Q: Was konfiguriert `x claude doubao` im Hintergrund?

Die folgenden Werte werden nur für den jeweiligen Start gesetzt, die globale Konfiguration bleibt unangetastet:

| Einstellung | Wert |
|---------|-------|
| API-Endpunkt | `https://ark.cn-beijing.volces.com/api/coding` |
| Hauptmodell | `doubao-seed-evolving` (überschreibbar mit `x doubao --cfg model=`) |
| Unteragenten-Modell | identisch mit dem Hauptmodell |
| Reasoning-Aufwand | `auto` (durch das Auto-Routing bestimmt) |

### Q: Funktioniert das direkt aus chinesischen Netzen?

Ja. Der Endpunkt läuft in der Peking-Region von Volcano Engine (`ark.cn-beijing.volces.com`) und ist ohne Proxy direkt erreichbar, mit stabiler Latenz.

### Q: Wie lässt sich der Verbrauch prüfen oder ein Authentifizierungsfehler beheben?

Zuerst prüfen, ob der Schlüssel korrekt gespeichert ist:

```bash
x doubao --cur codingapikey model
```

Meldet die Ausgabe einen fehlenden Schlüssel, `x doubao --cfg codingapikey=<Schlüssel>` erneut ausführen. Schlägt die Authentifizierung trotzdem fehl, sicherstellen, dass das Konto des Schlüssels ein aktives Coding-Plan-Abonnement besitzt und nicht nur Pay-as-you-go-Guthaben.
