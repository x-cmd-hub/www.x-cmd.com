---
url: /pt-pt/mod/mirror/gem.md
---
# x mirror gem

Configurar o espelho do gem para o desenvolvimento Ruby

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mirror gem ls](#x-mirror-gem-ls) | Listar as fontes de mirror disponíveis |
| [x mirror gem current](#x-mirror-gem-current) | Obter o URL da fonte de espelho atual |
| [x mirror gem set](#x-mirror-gem-set) | Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a |
| [x mirror gem unset](#x-mirror-gem-unset) | Repor a fonte oficial original |


### x mirror gem ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x mirror gem ls
```

### x mirror gem current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x mirror gem current
```

### x mirror gem set

Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x mirror gem set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x mirror gem unset

Repor a fonte oficial original


- **Utilização**:

```sh
x mirror gem unset
```