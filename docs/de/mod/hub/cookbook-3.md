---
url: /de/mod/hub/cookbook-3.md
---

# x hub selbst hosten

hub ist der Cloud-Sync- und Sharing-Dienst von [x-cmd](https://x-cmd.com). x-cmd liefert ein **Self-Hosting-Paket** mit: Deploye das x-hub-Backend und -Frontend in dein eigenes Cloudflare-Konto, alle Daten bleiben in deinem CF-Konto (D1 / R2 / KV).

::: info Vorteile des Self-Hosting
- **Der kostenlose Tarif reicht**: Cloudflare Free Plan plus kostenloses R2-Kontingent (10 GB Speicher) decken den Alltag von Einzelpersonen und kleinen Teams ab
- **Deine Daten bleiben in deinem Konto**: Jede Ressource wird unter deinem eigenen CF-Konto angelegt und ist jederzeit im Dashboard sichtbar und verwaltbar
:::

## 1. Voraussetzungen

::::ol
:::li Ein Cloudflare-Konto haben
Der kostenlose Tarif genügt. Falls du noch keins hast, registriere ein Cloudflare-Konto auf [dash.cloudflare.com](https://dash.cloudflare.com).
:::

:::li R2-Speicher aktivieren (einmalig, etwa 1 Minute)
hub speichert seine Dateien auf R2, ein neues Konto muss R2 also einmal aktivieren — danach musst du nie wieder darüber nachdenken:

1. Melde dich bei [dash.cloudflare.com](https://dash.cloudflare.com) an und öffne in der linken Seitenleiste **Storage & Databases → R2 Object Storage**
2. Folge den Hinweisen zur Aktivierung. — **Das kostenlose Kontingent umfasst 10 GB Speicher und 1 Million Class-A-Operationen pro Monat, mehr als genug für den Privatgebrauch**
:::
::::

## 2. Schnellstart

```bash
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```

::: tip Du willst das Script vorher ansehen, oder der Download klappt nicht?
Hole das Paket für deine Plattform (`vX.Y.Z_<os>_<arch>.tar.gz`) von den [Releases](https://github.com/x-cmd-hub/x-hub/releases), entpacke es und führe `bash deploy.sh` aus — der restliche Ablauf ist identisch.
:::

## 3. Prüfung nach dem Deployment

```bash
# Health-Check des Backends (die URL wird nach dem Deployment ausgegeben)
curl https://<worker-url>/ping
# sollte {"ping":"pong"} zurückgeben

# Frontend: öffne die am Ende des Deployments ausgegebene Pages-URL im Browser
```

Wenn beide Prüfungen durchlaufen, ist das Deployment fertig — lies die restlichen Abschnitte bei Bedarf.

## Kein Browser zum Anmelden? (Container / Server)

Bei einem normalen Deployment öffnet sich dein Browser, um dich bei Cloudflare anzumelden und die Freigabe zu erteilen; Container / VMs / Server haben keinen Browser, wechsle also zu einem **API-Token**.

::::ol
:::li Token-Verwaltungsseite öffnen
Melde dich bei [dash.cloudflare.com](https://dash.cloudflare.com) an → linke Seitenleiste **Manage Account → Account API Tokens** → **Create Token** oben rechts.
:::

:::li Einen eigenen Token erstellen
Überspringe die Vorlagenliste oben, scrolle zu **Create Custom Token → Get started** und gib dem Token einen Namen (z. B. `x-hub-deploy`).
:::

:::li Berechtigungen setzen
Schnellster Weg: **Read/Write all resources** wählen (voller Lese- und Schreibzugriff). Der Token ist temporär — lösche ihn, sobald das Deployment abgeschlossen ist (siehe Hinweis unten).
:::

:::li Token erzeugen und verwenden
Nachdem du den Token erstellt hast, kopiere den API-Token (er wird nur einmal angezeigt). Gib ihn dann im Container / in der VM ein:

```bash
export CLOUDFLARE_API_TOKEN=<your-token>
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```
:::
::::

:::details Fortgeschritten: Berechtigungen mit dem kleinstmöglichen Umfang
Du willst keinen vollen Zugriff gewähren? Füge im Abschnitt Permissions jede Zeile aus dieser Tabelle hinzu (die letzte wird nur mit einer eigenen Domain benötigt):

| # | Bereich | Ressource | Aktion |
|---|-------|----------|--------|
| 1 | Account | Workers Scripts | Edit |
| 2 | Account | Workers KV Storage | Edit |
| 3 | Account | Workers R2 Storage | Edit |
| 4 | Account | D1 | Edit |
| 5 | Account | Pages | Edit |
| 6 (optional) | Zone | Workers Routes | Edit |

Fehlt eine Zeile, schlägt der passende Schritt mit einem Berechtigungsfehler fehl (ohne D1 gibt es zum Beispiel keine Datenbank).
:::

::: warning
Ein geleakter Token ist gleichbedeutend mit geleakten Kontoberechtigungen. Widerrufe oder lösche ihn auf der Token-Verwaltungsseite, sobald du fertig bist.
:::

## 4. Eigene Konfiguration

Editiere vor dem Deployment `deploy.conf` im Paket (führe danach `bash deploy.sh` erneut aus, um die Änderungen anzuwenden):

| Option | Standard | Beschreibung |
|--------|---------|-------------|
| `WORKER_NAME` | `hub` | Name des Backend-Worker-Service (Kleinbuchstaben, Ziffern, Bindestriche) |
| `SHARE_DOMAIN` | leer | Root-Domain, die auf Cloudflare gehostet wird; leer lassen = wird beim Deployment abgefragt |
| `PAGES_PROJECT` | leer | Name des Frontend-Pages-Projekts; leer lassen = wird beim Deployment abgefragt (Standard `x-hub-web`) |
| `TRAFFIC_LIMIT_BYTES` | `1073741824` | Monatliches Traffic-Limit pro Nutzer (1 GB) |
| `R2_BUCKET` | `x-hub-files` | Name des R2-Buckets (ein vorhandener Bucket mit gleichem Namen wird wiederverwendet) |
| `D1_NAME` | `x-hub-db` | Name der D1-Datenbank (eine vorhandene Datenbank mit gleichem Namen wird wiederverwendet) |

### Zur Domain (SHARE_DOMAIN)

**Warum eine Domain konfigurieren**: Die einzige Funktion, die sie beeinflusst, ist das **Teilen über Subdomains** — einmal konfiguriert bekommt jeder Nutzer eine persönliche Freigabeseite unter `username.your-domain` (z. B. `alice.example.com`). Dafür muss eine `*.domain`-Wildcard-Route an den Worker gebunden werden, was nur mit einer auf Cloudflare gehosteten Domain funktioniert; `workers.dev` unterstützt das nicht. Eine eigene Domain sorgt außerdem für sauberere Adressen (`api.domain` / `hub.domain`) und macht die Abhängigkeit von öffentlichen Domains wie `workers.dev` / `pages.dev` überflüssig (die in manchen Netzen gesperrt sind).

**Ohne Domain**: Alles funktioniert. Das Backend läuft auf `<worker>.workers.dev`, das Frontend auf `<project>.pages.dev`; Sync, Dateien, Pfad-Freigaben über `/s/:id` und alle anderen Kernfunktionen laufen einwandfrei — nur das Teilen über Subdomains entfällt. Wenn du später eine Domain kaufst, hoste sie auf Cloudflare, setze `SHARE_DOMAIN` und führe `bash deploy.sh` erneut aus, um sie zu aktivieren.

**Mit Domain**: Hoste die Domain zuerst auf Cloudflare (Dashboard → Add a Site und folge den Hinweisen, um die Nameserver des Registrars auf die von CF vergebenen zu zeigen), setze dann `SHARE_DOMAIN` auf die Root-Domain — das Deploy-Script konfiguriert die Wildcard-Route und die Subdomain-Adressen automatisch.

## 5. Upgrade

Lade das neue Paket von den [Releases](https://github.com/x-cmd-hub/x-hub/releases) herunter, entpacke es und führe das Deployment im neuen Verzeichnis erneut aus:

```bash
tar -xzf vX.Y.Z_<os>_<arch>.tar.gz
cd vX.Y.Z_<os>_<arch>
bash deploy.sh    # wenn der bestehende Worker erkannt wird, wähle "Code aktualisieren" — alle Daten bleiben erhalten
```

Es ist kein Problem, wenn das neue Verzeichnis keine alte Konfiguration hat: Das Script findet die bestehende Installation in deinem Konto automatisch und verwendet alle Ressourcen wieder.

## 6. FAQ

:::details CORS-Fehler im Frontend {open}
Prüfe, ob `ALLOWED_ORIGINS` in der `wrangler.toml` im Deployment-Verzeichnis die Frontend-Domain enthält; ergänze sie, falls sie fehlt, und führe `bash deploy.sh` erneut aus.
:::

:::details Link zur E-Mail-Verifizierung liefert 404 {open}
Führe `grep FRONT_END_URL wrangler.toml` aus; der Wert sollte `https://<pages-project>.pages.dev` sein (die Frontend-Adresse, nicht die API-Adresse). Korrigiere ihn bei Bedarf und führe `bash deploy.sh` erneut aus.
:::

:::details R2-Fehler 10042 / R2 aktivieren {open}
R2 ist auf deinem CF-Konto noch nicht aktiviert: Dashboard → R2 Object Storage → aktivieren, dann das Deploy-Script erneut ausführen.
:::

## Support & Feedback

- Probleme melden: [Issues](https://github.com/x-cmd-hub/x-hub/issues)
- Mehr Doku in `deploy/docs/` und `docs/` im Deployment-Paket
