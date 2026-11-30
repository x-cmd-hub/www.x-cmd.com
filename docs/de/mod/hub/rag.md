---
url: /de/mod/hub/rag.md
---
# x hub rag

RAG-Wissensdatenbank — persönliche Wissensdokumente durchsuchen, hochladen und verwalten

## Beispiele

In der Wissensdatenbank nach Antworten suchen (standardmäßig mod + persönliche Wissensdatenbank).

```sh
x hub rag ask <question>
```

Nur die offiziellen x-cmd-Module-Dokumente durchsuchen.

```sh
x hub rag ask <question> --scope mod
```

Datei hochladen und für die KI-Suche indizieren (verbraucht Token).

```sh
x hub rag upload <file>
```

Hochgeladene Dateien der Wissensdatenbank auflisten.

```sh
x hub rag list
```

Den RAG-Token-Verbrauch dieses Monats anzeigen.

```sh
x hub rag quota
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hub rag ask](#x-hub-rag-ask) | In der Wissensdatenbank nach Antworten suchen. Standardmäßig werden mod und persönliche Wissensdatenbank durchsucht, der Bereich kann mit --scope angegeben werden. |
| [x hub rag upload](#x-hub-rag-upload) | Datei hochladen und für die KI-Suche indizieren. Verbraucht Token nach Dateigröße (~1 Byte = 1 Token). Erst nach dem nächsten AutoRAG-Synchronisationszyklus (bis zu 1 Stunde) auffindbar. Bei unzureichendem Token-Kontingent wird der Upload vollständig abgelehnt. |
| [x hub rag list](#x-hub-rag-list) | Hochgeladene Dateien der persönlichen Wissensdatenbank auflisten (flache Liste). |
| [x hub rag delete](#x-hub-rag-delete) | Datei oder Verzeichnis aus der Wissensdatenbank löschen (Verzeichnisse werden rekursiv entfernt). Bereits verbrauchte Index-Token werden nicht erstattet. |
| [x hub rag quota](#x-hub-rag-quota) | RAG-Token-Verbrauch dieses Monats, verbleibendes Kontingent und Zurücksetzungszeit anzeigen. |


### x hub rag ask

In der Wissensdatenbank nach Antworten suchen. Standardmäßig werden mod und persönliche Wissensdatenbank durchsucht, der Bereich kann mit --scope angegeben werden.


- **Verwendung**:

```sh
x hub rag ask <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die zu suchende Frage. |


### x hub rag upload

Datei hochladen und für die KI-Suche indizieren. Verbraucht Token nach Dateigröße (~1 Byte = 1 Token). Erst nach dem nächsten AutoRAG-Synchronisationszyklus (bis zu 1 Stunde) auffindbar. Bei unzureichendem Token-Kontingent wird der Upload vollständig abgelehnt.


- **Verwendung**:

```sh
x hub rag upload|put <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der hochzuladenden Datei. |


### x hub rag list

Hochgeladene Dateien der persönlichen Wissensdatenbank auflisten (flache Liste).


- **Verwendung**:

```sh
x hub rag list|ls
```

### x hub rag delete

Datei oder Verzeichnis aus der Wissensdatenbank löschen (Verzeichnisse werden rekursiv entfernt). Bereits verbrauchte Index-Token werden nicht erstattet.


- **Verwendung**:

```sh
x hub rag delete|rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name der Datei oder Pfad des zu löschenden Verzeichnisses. |


### x hub rag quota

RAG-Token-Verbrauch dieses Monats, verbleibendes Kontingent und Zurücksetzungszeit anzeigen.


- **Verwendung**:

```sh
x hub rag quota
```