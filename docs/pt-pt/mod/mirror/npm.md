---
url: /pt-pt/mod/mirror/npm.md
---
# x mirror npm

Configurar o espelho do npm para o desenvolvimento Javascript/Typescript

## Exemplos

Listar as fontes de espelho do npm disponíveis

```sh
x mirror npm ls
```

Obter o URL da fonte de espelho atualmente usada pelo npm

```sh
x mirror npm current
```

Configurar o npm para usar a fonte de espelho da Alibaba Cloud

```sh
x mirror npm set npmmirror
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mirror npm ls](#x-mirror-npm-ls) | Listar as fontes de mirror disponíveis |
| [x mirror npm set](#x-mirror-npm-set) | Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a |
| [x mirror npm current](#x-mirror-npm-current) | Obter o URL da fonte de espelho atual |
| [x mirror npm unset](#x-mirror-npm-unset) | Repor a fonte oficial original |


### x mirror npm ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x mirror npm ls
```

### x mirror npm set

Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x mirror npm set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x mirror npm current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x mirror npm current
```

### x mirror npm unset

Repor a fonte oficial original


- **Utilização**:

```sh
x mirror npm unset
```