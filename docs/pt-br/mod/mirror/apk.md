---
url: /pt-br/mod/mirror/apk.md
---
# x mirror apk

Configurar o espelho do apk para alpine

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror apk ls](#x-mirror-apk-ls) | Listar as fontes de espelho disponíveis |
| [x mirror apk current](#x-mirror-apk-current) | Obter a URL da fonte de espelho atual |
| [x mirror apk set](#x-mirror-apk-set) | Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a |
| [x mirror apk unset](#x-mirror-apk-unset) | Redefinir a fonte para a oficial original |


### x mirror apk ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x mirror apk ls
```

### x mirror apk current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x mirror apk current
```

### x mirror apk set

Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a


- **Uso**:

```sh
x mirror apk set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x mirror apk unset

Redefinir a fonte para a oficial original


- **Uso**:

```sh
x mirror apk unset
```