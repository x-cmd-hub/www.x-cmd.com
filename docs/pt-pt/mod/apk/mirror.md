---
url: /pt-pt/mod/apk/mirror.md
---
# x apk mirror

Definir o mirror do apk para debian/ubuntu

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x apk mirror ls](#x-apk-mirror-ls) | Listar as fontes de mirror disponíveis |
| [x apk mirror current](#x-apk-mirror-current) | Obter o url da fonte de mirror atual |
| [x apk mirror set](#x-apk-mirror-set) | Definir a fonte de mirror: seleciona uma das fontes atuais e depois define-a |
| [x apk mirror unset](#x-apk-mirror-unset) | Repor a fonte oficial original |


### x apk mirror ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x apk mirror ls
```

### x apk mirror current

Obter o url da fonte de mirror atual


- **Utilização**:

```sh
x apk mirror current
```

### x apk mirror set

Definir a fonte de mirror: seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x apk mirror set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x apk mirror unset

Repor a fonte oficial original


- **Utilização**:

```sh
x apk mirror unset
```