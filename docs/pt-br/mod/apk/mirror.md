---
url: /pt-br/mod/apk/mirror.md
---
# x apk mirror

Definir o espelho do apk para debian/ubuntu

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x apk mirror ls](#x-apk-mirror-ls) | Listar as fontes de espelho disponíveis |
| [x apk mirror current](#x-apk-mirror-current) | Obter a url da fonte de espelho atual |
| [x apk mirror set](#x-apk-mirror-set) | Definir a fonte de espelho: selecione uma das fontes atuais e depois defina-a |
| [x apk mirror unset](#x-apk-mirror-unset) | Redefinir a fonte para a oficial original |


### x apk mirror ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x apk mirror ls
```

### x apk mirror current

Obter a url da fonte de espelho atual


- **Uso**:

```sh
x apk mirror current
```

### x apk mirror set

Definir a fonte de espelho: selecione uma das fontes atuais e depois defina-a


- **Uso**:

```sh
x apk mirror set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x apk mirror unset

Redefinir a fonte para a oficial original


- **Uso**:

```sh
x apk mirror unset
```