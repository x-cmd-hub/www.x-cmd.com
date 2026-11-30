---
url: /de/mod/jina.md
---
# x jina

CLI für jina.ai, bietet Funktionen zum Abrufen von Website-Inhalten und zum Erzeugen von Vektordaten usw.


::: tip
- Jina API-Schlüssel abrufen: https://jina.ai/embeddings/#apiform
- In der interaktiven Umgebung mit `x jina init` die Konfiguration initialisieren. Die Konfiguration wird lokal gespeichert.
- Befehl `x jina --cfg apikey=<apikey>` ausführen, um den API-Schlüssel hinzuzufügen.
:::


## Beispiele

Den Inhalt der x-cmd-Website abrufen, im Markdown-Format zurückgegeben; Kurzform von 'x jina reader https://x-cmd.com'

```sh
x jina https://x-cmd.com
```

Den Inhalt der x-cmd-Website abrufen, im HTML-Format zurückgegeben

```sh
x jina reader --html https://x-cmd.com
```

Alle Embedding-Modelle auflisten

```sh
x jina embed model ls
```

Vektordaten für die Zeichenkette 'how are you' erzeugen

```sh
x jina embed generate how are you
```

Vektordaten für die Zeichenkette 'license file' erzeugen

```sh
x jina embed generate --file ./license
```

Vektordaten für die Zeichenkette "how are you" streamweise erzeugen

```sh
echo how are you | x jina embed generate -
```

Die LICENSE-Datei mit dem Trennzeichen '\n' aufteilen und die drei Sätze mit der höchsten Ähnlichkeit zur Vektordarstellung von 'how are you' finden

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Herausfinden, welche der Dateien a und b die höchste Ähnlichkeit zum Inhalt von 'how are you' aufweist

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

Alle Reranker-Modelle auflisten

```sh
x jina reranker model ls
```
## Einführung



Aufbauend auf der Schnittstelle des Unternehmens jina.ai bietet das Jina-Modul vor allem die folgenden Funktionen:


- Web Reader
- Text Embedding
- Information rerank



## Kernmerkmale

Durch die Reader-Funktion des Jina-Moduls geben wir großen KI-Modellen die Fähigkeit, Webseiteninhalte bequem und in Echtzeit abzurufen.

Ob es lokale Modelle wie llmf und ollama sind oder Cloud-Modelle wie ChatGPT, Kimi und Gemini: Sie alle können Webseiteninhalte abrufen und in Echtzeit verarbeiten.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x jina init](/de/mod/jina/init.md) | Die Konfiguration im interaktiven Modus initialisieren |
| [x jina --cfg](/de/mod/jina/--cfg.md) | Konfigurationselemente wie apikey verwalten |
| [x jina embedding](/de/mod/jina/embedding.md) | Die Bedeutung von Text mit Vektoren darstellen |
| [x jina reranker](/de/mod/jina/reranker.md) | Reranker-Daten erzeugen |
| [x jina reader](/de/mod/jina/reader.md) | Website-Daten abrufen |
| [x jina search](/de/mod/jina/search.md) | Die Abfrage im Web suchen und die fünf besten Ergebnisse zurückgeben |
