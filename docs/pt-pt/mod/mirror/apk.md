---
url: /pt-pt/mod/mirror/apk.md
---
# x mirror apk

Configurar o espelho do apk para alpine

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mirror apk ls](#x-mirror-apk-ls) | Listar as fontes de mirror disponíveis |
| [x mirror apk current](#x-mirror-apk-current) | Obter o URL da fonte de espelho atual |
| [x mirror apk set](#x-mirror-apk-set) | Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a |
| [x mirror apk unset](#x-mirror-apk-unset) | Repor a fonte oficial original |


### x mirror apk ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x mirror apk ls
```

### x mirror apk current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x mirror apk current
```

### x mirror apk set

Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x mirror apk set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x mirror apk unset

Repor a fonte oficial original


- **Utilização**:

```sh
x mirror apk unset
```