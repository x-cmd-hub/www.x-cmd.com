---
url: /de/mod/eget.md
---
# x eget

Vorkompilierte Binärdateien aus GitHub/GitLab/Codeberg-Releases herunterladen und installieren (inspiriert von zyedidia/eget); `x eget use <name>` installiert in einem Schritt nach ~/.local/bin, und bei bekannten Projekten wird ein Kurzname (z. B. `x eget use jq`) über die x-install-Datenbank automatisch zum Quellrepo ergänzt; unterstützt GHPROXY zum Beschleunigen von GitHub-Downloads; bei langsamen Downloads wird automatisch auf das eget-Hosting von x-cmd umgeleitet (bleibt in der China-Region nutzbar).


::: tip
Reine Shell-Neuimplementierung, 100 % kompatibel zur zyedidia/eget-CLI (inaktiv). MIT-Lizenz.
:::

::: tip
Empfohlen: `x eget use [owner/]<repo>` — lädt aus dem offiziellen Release herunter und installiert nach ~/.local/bin (x-cmd fügt ~/.local/bin automatisch dem PATH hinzu).
:::

::: tip Die Vervollständigung von Kurznamen (z. B. `x eget use jq` → jqlang/jq) wird von der x-install-Datenbank bereitgestellt.
Diese Datenbank existiert ausschließlich, um gebräuchliche Projektnamen bequem auf ihre Quell-Repos abzubilden — sie ist **KEINE Empfehlung und KEINE Sicherheitsprüfung** der Projekte selbst. Prüfen Sie die Vertrauenswürdigkeit vor der Installation.

Siehe https://x-cmd.com/install oder führen Sie `x i` zum interaktiven Durchsuchen aus.

Wenn Sie der Projektautor sind und Ihr Projekt in die Datenbank aufnehmen möchten, siehe https://x-cmd.com/install/submit.
:::

::: tip Unterstützung mehrerer Forge-Plattformen: GitHub, GitLab, Codeberg. Mit den Kurzformen gh:/gl:/cb: angeben.
z. B. lädt x eget gl:owner/repo von GitLab. Gitee wird nicht unterstützt (erfordert eine Anmeldung).
:::

::: tip
x eget lädt direkt aus dem Repo des Autors — alle Versionen sind nach Bedarf verfügbar. x pkg ist der kuratierte stabile Kanal von x-cmd und liefert ausschließlich geprüfte Releases.
:::

::: tip
Entwickler verpacken und veröffentlichen Releases gemäß den Namenskonventionen, Benutzer laden mit x eget sofort herunter und starten mit x eget snap sofort.
:::

::: tip Wenn ein Download auf Geschwindigkeitsprobleme stößt (besonders in der China-Region), leitet x-cmd den Vorgang automatisch über
sein eget-Hosting um, um den Download abzuschließen — ein Feature, keine Konfiguration, nichts einzustellen, sodass `x eget`

in jedem Netzwerk einfach funktioniert. Der Umschaltgrund wird im Log benannt (z. B. `stalled (connection too slow)`);

mit --no-mirror deaktivierbar.
:::

::: tip Ob Sie Ihren eigenen ghproxy oder das obige eget-Hosting von x-cmd verwenden, nur der Asset-Download wird umgeleitet —
api.github.com bleibt immer direkt. GitHub-Downloads werden standardmäßig per SHA-256 geprüft, wobei der Digest

direkt von api.github.com geholt und niemals über ein Hosting bezogen wird, sodass die Prüfsumme vertrauenswürdig bleibt

und den gehosteten Asset verifizieren kann und so Integrität und Sicherheit garantiert. Die Release-APIs von GitLab / Codeberg

haben kein Digest-Feld, daher überspringen diese Links die Prüfung still; mit --no-verify deaktivierbar.
:::

::: tip Wie die Ratenbegrenzung auf api.github.com vermieden wird (60 req/hr unauthentifiziert). Token-Kette: `EGET_GITHUB_TOKEN` → `GITHUB_TOKEN`
→ `GH_TOKEN` → `gh auth token` — Benutzer mit konfiguriertem `gh` CLI erhalten automatisch das authentifizierte Kontingent von 5000/hr, ohne Env-Variable

zu exportieren. Ist kein Token verfügbar (oder greift auch die Auth-Begrenzung), weichen wir auf das Abgreifen der HTML-Seite der GitHub-Releases

(`expanded_assets/<tag>`) für die Asset-Links aus — dieser Weg wird kaum gedrosselt. Im Alltag stößt man praktisch nie auf ein Limit.

In CI-/Compliance-Szenarien setzen Sie `EGET_NO_GH_AUTH_TOKEN=1`, um die automatische `gh auth token`-Suche zu deaktivieren — es werden nur explizite

Env-Variablen berücksichtigt.
:::

::: info Env `___X_CMD_GHPROXY_ENDPOINT`: leitet langsame GitHub-Downloads über einen Proxy. Gilt nur für Asset-Downloads von github.com — api.github.com und andere Forge-Plattformen (gitlab / codeberg) sind nicht betroffen.
Zwei Endpoint-Formen werden automatisch erkannt:
  - prefix:  `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com"`         =&gt; https://your-proxy.example.com/https://github.com/...
  - replace: `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com/github.com"` =&gt; https://your-proxy.example.com/github.com/...

Abschließende Schrägstriche werden normalisiert. Einmal gesetzt wirkt es auf `x eget` und `x eget snap`; das Download-Log gibt `Using GHPROXY: ...` aus.
:::


## Beispiele

Nach ~/.local/bin installieren (empfohlen)

```sh
x eget use fzf
```

Eine per use installierte Binärdatei entfernen

```sh
x eget unuse fzf
```

Sofort herunterladen und ausführen, keine PATH-Installation (wie npx)

```sh
x eget snap fzf -- --version
```

Alle per eget installierbaren Pakete aus dem x-install-Index durchsuchen (~800+)

```sh
x eget ls
```

Alle Releases eines Repos auflisten

```sh
x eget ls fzf
```

Originales eget: Standard-Binärdatei in das aktuelle Verzeichnis herunterladen

```sh
x eget BurntSushi/ripgrep
```

Originales eget: in ein bestimmtes Verzeichnis herunterladen

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

Originales eget: eine bestimmte Version herunterladen

```sh
x eget --tag v2.42.1 cli/cli
```

Originales eget: plattformübergreifender Download

```sh
x eget --system linux/amd64 cli/cli
```

Originales eget: über eine URL herunterladen

```sh
x eget https://github.com/x-cmd-build/rumdl/releases/tag/0.1.25
```

Originales eget: über den Kurznamen von GitLab herunterladen

```sh
x eget gl:owner/repo
```

Release-JSON aus der Pipe lesen und jedes Asset mit seinem fit-Label versehen

```sh
< release.json x eget classify --tsv
```

Asset-JSON direkt in classify leiten; fit-Liste mit angehängten sha256/sig erhalten

```sh
x eget asset owner/repo --json | x eget classify --json
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x eget download](/de/mod/eget/download.md) | Binärdatei herunterladen und installieren — das Standardverhalten; der Subbefehl kann weggelassen werden (`x eget <repo>`) |
| [x eget snap](/de/mod/eget/snap.md) | Sofort herunterladen und ausführen, ohne Installation in PATH; wie npx |
| [x eget use](/de/mod/eget/use.md) | Binärdatei nach ~/.local/bin installieren |
| [x eget unuse](/de/mod/eget/unuse.md) | Per use installierte Binärdatei entfernen |
| [x eget usels](/de/mod/eget/usels.md) | Alle mit use installierten Einträge auflisten (owner/repo und Binärname), TSV mit Kopfzeile |
| [x eget upgrade](/de/mod/eget/upgrade.md) | use-installierte Binärdateien auf die neueste Release aktualisieren (Snap-Cache bedeutet, dass wiederholtes 'use' nicht automatisch aktualisiert) |
| [x eget which](/de/mod/eget/which.md) | Vollständigen Pfad einer aus dem Snap-Cache bezogenen Binärdatei finden (kein Entpacken, kein Download — gibt nur den zwischengespeicherten Pfad zurück) |
| [x eget ls](/de/mod/eget/ls.md) | Ohne Argumente alle mit eget installierbaren Pakete aus der x install-Datenbank auflisten; mit einem Repo dessen Releases oder die Artefakte eines bestimmten Releases auflisten |
| [x eget fit](/de/mod/eget/fit.md) | Routing zum besten Asset pro Slot (platform/* + runtime/*) |
| [x eget assetfit](/de/mod/eget/assetfit.md) | Ansicht pro Asset – jedes Asset mit seinem fit-Label versehen |
| [x eget lsasset](/de/mod/eget/lsasset.md) | Assets eines Releases als einheitliches JSON ausgeben (ohne Asset-Auswahl-Pipeline) |
| [x eget resolve](/de/mod/eget/resolve.md) | Best passendes Asset bestimmen, ohne herunterzuladen |
| [x eget lsassetmap](/de/mod/eget/lsassetmap.md) | Den besten Kandidaten je Plattform als TSV ausgeben (unabhängige Diagnose – ändert die Download-Auswahl nicht) |
| [x eget extract](/de/mod/eget/extract.md) | Binärdatei aus einem lokalen Archiv entpacken |
| [x eget cache](/de/mod/eget/cache.md) | Einheitliche Verwaltung der eget-Caches (roharchive + entpackte Snap-Binärdateien) |
| [x eget rate](/de/mod/eget/rate.md) | GitHub-API-Ratenlimit anzeigen |
| [x eget html](/de/mod/eget/html.md) | HTML der GitHub-Releases-Seite auslesen, um Release-Info zu erhalten (Fallback bei API-Drosselung) |
| [x eget detect-test](/de/mod/eget/detect-test.md) | Scoring-Algorithmus mit ausführlicher Ausgabe ausführen, ohne Download |
| [x eget detect-scoring2](/de/mod/eget/detect-scoring2.md) | BISCORING (bidirektionales Plattform-übergreifendes Scoring) ausführen — zählt nur Assets, die für die Zielplattform bestimmt sind, und lehnt Fallbacks mit hartem Konflikt ab |
| [x eget detect-orig](/de/mod/eget/detect-orig.md) | Original-Tier-Matching-Algorithmus (Stil zyedidia/eget) ausführen, kein Download |
| [x eget parse](/de/mod/eget/parse.md) | Rohes Release-JSON von stdin lesen, Zeilen pro Asset ausgeben (reiner stdin-Operator) |
| [x eget classify](/de/mod/eget/classify.md) | Release-JSON von stdin lesen, jedes Asset mit seinem Fit labeln (reiner stdin-Operator) |
