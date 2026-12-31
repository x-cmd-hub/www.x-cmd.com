---
url: /pt-br/mod/mirror/go.md
---
# x mirror go

Configurar o espelho do go

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror go ls](#x-mirror-go-ls) | Listar as fontes de espelho disponíveis |
| [x mirror go current](#x-mirror-go-current) | Obter a URL da fonte de espelho atual |
| [x mirror go set](#x-mirror-go-set) | Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a |
| [x mirror go unset](#x-mirror-go-unset) | Redefinir a fonte para a oficial original |


### x mirror go ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x mirror go ls
```

### x mirror go current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x mirror go current
```

### x mirror go set

Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a


- **Uso**:

```sh
x mirror go set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x mirror go unset

Redefinir a fonte para a oficial original


- **Uso**:

```sh
x mirror go unset
```