---
url: /pt-pt/mod/mirror/pnpm.md
---
# x mirror pnpm

Configurar o espelho do pnpm para o desenvolvimento Javascript/Typescript

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mirror pnpm ls](#x-mirror-pnpm-ls) | Listar as fontes de mirror disponíveis |
| [x mirror pnpm set](#x-mirror-pnpm-set) | Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a |
| [x mirror pnpm current](#x-mirror-pnpm-current) | Obter o URL da fonte de espelho atual |
| [x mirror pnpm unset](#x-mirror-pnpm-unset) | Repor a fonte oficial original |


### x mirror pnpm ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x mirror pnpm ls
```

### x mirror pnpm set

Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x mirror pnpm set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x mirror pnpm current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x mirror pnpm current
```

### x mirror pnpm unset

Repor a fonte oficial original


- **Utilização**:

```sh
x mirror pnpm unset
```