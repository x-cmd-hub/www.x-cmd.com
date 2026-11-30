---
url: /de/mod/jina/--cfg.md
---
# x jina --cfg

Konfigurationselemente wie apikey verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x jina --cfg cat](#x-jina-cfg-cat) | Konfigurationselement ausgeben |
| [x jina --cfg apikey=](#x-jina-cfg-apikey) | API-Schlüssel |
| [x jina --cfg embedModel=](#x-jina-cfg-embedmodel) | Embedding-Modell auswählen |
| [x jina --cfg rerankerModel=](#x-jina-cfg-rerankermodel) | Reranker-Modell auswählen |
| [x jina --cfg proxy=](#x-jina-cfg-proxy) | Proxy einstellen |
| [x jina --cfg set](#x-jina-cfg-set) | Jina-Konfiguration einstellen |
| [x jina --cfg rm](#x-jina-cfg-rm) | Angegebenes Konfigurationselement entfernen |


### x jina --cfg cat

Konfigurationselement ausgeben


- **Verwendung**:

```sh
x jina --cfg|cfg cat
```

### x jina --cfg apikey=

API-Schlüssel


- **Verwendung**:

```sh
x jina --cfg|cfg apikey=
```

### x jina --cfg embedModel=

Embedding-Modell auswählen


- **Verwendung**:

```sh
x jina --cfg|cfg embedModel=
```

### x jina --cfg rerankerModel=

Reranker-Modell auswählen


- **Verwendung**:

```sh
x jina --cfg|cfg rerankerModel=
```

### x jina --cfg proxy=

Proxy einstellen


- **Verwendung**:

```sh
x jina --cfg|cfg proxy=
```

### x jina --cfg set

Jina-Konfiguration einstellen


- **Verwendung**:

```sh
x jina --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `embedModel=` &#124; `rerankerModel=` &#124; `proxy` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x jina --cfg set apikey=](#x-jina-cfg-set-apikey) | privater Token |
| [x jina --cfg set embedModel=](#x-jina-cfg-set-embedmodel) | Embedding-Modell auswählen |
| [x jina --cfg set rerankerModel=](#x-jina-cfg-set-rerankermodel) | Reranker-Modell auswählen |
| [x jina --cfg set proxy=](#x-jina-cfg-set-proxy) | Proxy-Konfiguration |


### x jina --cfg set apikey=

privater Token


- **Verwendung**:

```sh
x jina --cfg|cfg set apikey=
```

### x jina --cfg set embedModel=

Embedding-Modell auswählen


- **Verwendung**:

```sh
x jina --cfg|cfg set embedModel=
```

### x jina --cfg set rerankerModel=

Reranker-Modell auswählen


- **Verwendung**:

```sh
x jina --cfg|cfg set rerankerModel=
```

### x jina --cfg set proxy=

Proxy-Konfiguration


- **Verwendung**:

```sh
x jina --cfg|cfg set proxy=
```

### x jina --cfg rm

Angegebenes Konfigurationselement entfernen


- **Verwendung**:

```sh
x jina --cfg|cfg rm
```