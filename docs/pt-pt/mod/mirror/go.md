---
url: /pt-pt/mod/mirror/go.md
---
# x mirror go

Configurar o espelho do go

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mirror go ls](#x-mirror-go-ls) | Listar as fontes de mirror disponíveis |
| [x mirror go current](#x-mirror-go-current) | Obter o URL da fonte de espelho atual |
| [x mirror go set](#x-mirror-go-set) | Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a |
| [x mirror go unset](#x-mirror-go-unset) | Repor a fonte oficial original |


### x mirror go ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x mirror go ls
```

### x mirror go current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x mirror go current
```

### x mirror go set

Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x mirror go set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x mirror go unset

Repor a fonte oficial original


- **Utilização**:

```sh
x mirror go unset
```