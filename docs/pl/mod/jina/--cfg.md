---
url: /pl/mod/jina/--cfg.md
---
# x jina --cfg

Zarządzaj elementami konfiguracji, takimi jak apikey, itp.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x jina --cfg cat](#x-jina-cfg-cat) | Wyświetl element konfiguracji |
| [x jina --cfg apikey=](#x-jina-cfg-apikey) | klucz API |
| [x jina --cfg embedModel=](#x-jina-cfg-embedmodel) | Wybór modelu embeddingu |
| [x jina --cfg rerankerModel=](#x-jina-cfg-rerankermodel) | Wybór modelu rerankera |
| [x jina --cfg proxy=](#x-jina-cfg-proxy) | Ustaw proxy |
| [x jina --cfg set](#x-jina-cfg-set) | Ustaw konfigurację jina |
| [x jina --cfg rm](#x-jina-cfg-rm) | Usuń wskazany element konfiguracji |


### x jina --cfg cat

Wyświetl element konfiguracji


- **Użycie**:

```sh
x jina --cfg|cfg cat
```

### x jina --cfg apikey=

klucz API


- **Użycie**:

```sh
x jina --cfg|cfg apikey=
```

### x jina --cfg embedModel=

Wybór modelu embeddingu


- **Użycie**:

```sh
x jina --cfg|cfg embedModel=
```

### x jina --cfg rerankerModel=

Wybór modelu rerankera


- **Użycie**:

```sh
x jina --cfg|cfg rerankerModel=
```

### x jina --cfg proxy=

Ustaw proxy


- **Użycie**:

```sh
x jina --cfg|cfg proxy=
```

### x jina --cfg set

Ustaw konfigurację jina


- **Użycie**:

```sh
x jina --cfg|cfg set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `embedModel=` &#124; `rerankerModel=` &#124; `proxy` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x jina --cfg set apikey=](#x-jina-cfg-set-apikey) | token prywatny |
| [x jina --cfg set embedModel=](#x-jina-cfg-set-embedmodel) | Wybór modelu embeddingu |
| [x jina --cfg set rerankerModel=](#x-jina-cfg-set-rerankermodel) | Wybór modelu rerankera |
| [x jina --cfg set proxy=](#x-jina-cfg-set-proxy) | Konfiguracja proxy |


### x jina --cfg set apikey=

token prywatny


- **Użycie**:

```sh
x jina --cfg|cfg set apikey=
```

### x jina --cfg set embedModel=

Wybór modelu embeddingu


- **Użycie**:

```sh
x jina --cfg|cfg set embedModel=
```

### x jina --cfg set rerankerModel=

Wybór modelu rerankera


- **Użycie**:

```sh
x jina --cfg|cfg set rerankerModel=
```

### x jina --cfg set proxy=

Konfiguracja proxy


- **Użycie**:

```sh
x jina --cfg|cfg set proxy=
```

### x jina --cfg rm

Usuń wskazany element konfiguracji


- **Użycie**:

```sh
x jina --cfg|cfg rm
```