---
url: /pt-pt/mod/mirror/dnf.md
---
# x mirror dnf

Configurar o espelho do dnf para dnf

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mirror dnf ls](#x-mirror-dnf-ls) | Listar as fontes de mirror disponíveis |
| [x mirror dnf current](#x-mirror-dnf-current) | Obter o URL da fonte de espelho atual |
| [x mirror dnf set](#x-mirror-dnf-set) | Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a |
| [x mirror dnf unset](#x-mirror-dnf-unset) | Repor a fonte oficial original |


### x mirror dnf ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x mirror dnf ls
```

### x mirror dnf current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x mirror dnf current
```

### x mirror dnf set

Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x mirror dnf set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x mirror dnf unset

Repor a fonte oficial original


- **Utilização**:

```sh
x mirror dnf unset
```