---
url: /pt-br/mod/mirror/pnpm.md
---
# x mirror pnpm

Configurar o espelho do pnpm para o desenvolvimento Javascript/Typescript

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror pnpm ls](#x-mirror-pnpm-ls) | Listar as fontes de espelho disponíveis |
| [x mirror pnpm set](#x-mirror-pnpm-set) | Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a |
| [x mirror pnpm current](#x-mirror-pnpm-current) | Obter a URL da fonte de espelho atual |
| [x mirror pnpm unset](#x-mirror-pnpm-unset) | Redefinir a fonte para a oficial original |


### x mirror pnpm ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x mirror pnpm ls
```

### x mirror pnpm set

Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a


- **Uso**:

```sh
x mirror pnpm set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x mirror pnpm current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x mirror pnpm current
```

### x mirror pnpm unset

Redefinir a fonte para a oficial original


- **Uso**:

```sh
x mirror pnpm unset
```