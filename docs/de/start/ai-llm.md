---
url: /de/start/ai-llm.md
---

# Arbeit an AI/LLM

x-cmd setzt sich dafür ein, AI/LLM-Fähigkeiten auf einfachste Weise einzuführen, um die Arbeitseffizienz der Nutzer zu steigern.


## Lokale Modelle und Cloud-Modelle ergänzen sich, jedes zeigt seine Stärken

1. Wir haben die CLIs der verschiedenen LLM-Dienste auf einheitliche Weise verpackt. Nutzer können `@gpt`, `@gpt4`, `@gpt`, `@gemini`, `@o` (ollama) nahtlos zusammen mit der aktuellen Shell-Umgebung (Variablen, Dateien) nutzen, um mit einem LLM zu chatten.
2. Wir glauben, dass ein lokales LLM die Privatsphäre schützen und ein Cloud-LLM ergänzen kann; unsere Lösung ist auf der nahtlosen Interaktion zwischen lokalem LLM und Cloud-LLM aufgebaut, sodass jedes seine Stärken zeigt.
3. Bei lokalen Modelldiensten konzentrieren wir uns auf die Unterstützung von [ollama](https://ollama.ai); auf Basis tatsächlicher Nutzungserfahrung haben wir `ls` (lokal heruntergeladene Modelle ansehen), `la` (verfügbare Modelliste ansehen), `run` und `pull` erweitert; zusätzlich haben wir auf Basis der ollama-api auch Schnittstellen implementiert, die konsistent zu den Modulen openai, gemini, mistral und moonshot sind.


Hier sind Demonstrationen der Interaktion mit gemini, ollama und gpt-4o, um Aufgaben zu erledigen.

## KI-Anwendungsmodule

Wir konzentrieren uns darauf, das Erlebnis mit LLM in der Kommandozeilennutzung zu verbessern und Nutzern zu helfen, mit LLM-Unterstützung effizienter Aufgaben zu erledigen:

1. [co-Modul -- copilot](https://x-cmd.com/mod/co): x-cmd wird alle traditionellen Befehle erweitern, die mit LLM verbessert werden können. Wir werden Prompts hinzufügen, um LLM-Halluzinationen zu verringern, mit dem Endziel, dass Modelle wie llama 3 8B in den meisten Szenarien korrekte Befehle aus der natürlichen Sprache der Nutzer erzeugen können.
2. Alle Ergebnisse der Kommandozeile können an LLM-CLIs mit Chat-Schnittstelle gepipedt werden -- @o ([ollama](/de/mod/ollama.md)), @gpt ([openai](/de/mod/openai.md), gpt3.5), @gpt4 ([openai](/de/mod/openai.md) gpt4), @gemini ([gemini](/de/mod/gemini.md)) -- entweder um anhand von Nutzerprompts Text zu erzeugen oder um einen Chat zu starten und die Ergebnisse zu besprechen.
3. x-cmd wird die LLM-Fähigkeiten voll ausschöpfen und LLM-Anwendungsmodule anbieten wie Übersetzung (tran), Schreiben ([writer](/de/mod/writer.md)), lokale Bild-zu-Text-Umwandlung (llava) und lokale Audio-zu-Text-Umwandlung ([whisper](/de/mod/whisper.md)).

In Entwicklung, bleib dran:

1. Jeder Bereich kann maßgeschneidert werden. Dank der leicht kombinierbaren und erweiterbaren Shell von x-cmd werden wir mit dem x-cmd-Modulmechanismus und der LLM-Agent-Technologie die Funktionen traditioneller Befehle erweitern.
2. x-cmd wird seine 500+ Open-Source-pkgs nutzen, um dem LLM mehr Antrieb zu geben.


Hier sind einige Versuche mit co und tran.


## Verwandte [AI/LLM-Module](/de/mod/llmf.md)

- API-Client:
  - [openai](/de/mod/openai.md): OpenAI-Webservice-Client
  - [gemini](/de/mod/gemini.md): Gemini-Webservice-Client
  - [mistral](/de/mod/mistral.md): Mistral-Webservice-Client
  - [moonshot](/de/mod/moonshot.md): Moonshot-Webservice-Client
  - [jina](/de/mod/jina.md): Jina-Webservice-Client

- Lokale Modelle und Anwendungsmodule:
  - [ollama](/de/mod/ollama.md): Ollama-CLI-Erweiterung (interaktive Erweiterungen für ls, la, run, pull) und Webservice-Client
  - [llmf](/de/mod/llmf.md): Dieses Modul bietet lokale Modellverwaltung und einen auf llamacpp basierenden API-Webservice-Client
  - llava
  - [whisper](/de/mod/whisper.md): Lokale KI-Spracherkennung

- Anwendungen:
  - tran: Übersetzungsmodul für mehrere Formate und Batch-Verarbeitungsumgebungen (TODO)
  - txt: Textinhalte über die Kommandozeile verwalten
  - md: Markdown-Dokumente eleganter mit Syntaxhervorhebung ansehen. (TODO)
  - chat: Chatgpt-Kommandozeilenwerkzeug
  - coco: coco bietet codebezogene Operationen; unsere Sprachmodule bieten `,` und `,,` Unterstützung
  - co: Abkürzung für copilot, erzeugt lokal ausführbare Shell-Befehle, möglichst Einzeiler

## Verwandte [AI/LLM-Pakete](/de/pkg/whispercpp.md)

- [how2](/de/pkg/how2.md): how2 ist ein Werkzeug, um den einfachsten Weg zu finden, eine Aufgabe in der Unix-Shell zu erledigen.
- [catai](/de/pkg/catai.md): CatAI ist eine in TypeScript entwickelte Kommandozeilen-Software, die Nutzern erlaubt, GGUF-Modelle (Generalized Galerkin Unstructured Finite element) auf ihrem Rechner über eine Chat-Oberfläche zu betreiben.
- [whispercpp](/de/pkg/whispercpp.md): whisper.cpp ist eine leichtgewichtige intelligente Spracherkennungsbibliothek, geschrieben in C/C++, eine Portierung auf Basis des Whisper-Modells von OpenAI, die darauf ausgelegt ist, die Audio-zu-Text-Funktionalität durch Deep-Learning-Modelle zu erreichen.
- llamafile:

## TODO

Es tauchen derzeit zu viele KI-Softwareprodukte auf, und wir können nicht alle in pkg integrieren. Hier sind zuerst nicht integrierte KI-Werkzeuge aufgeführt, zu denen Nutzer auch nachschlagen können:

- [LocalAI](https://localai.io/basics/getting_started/)
