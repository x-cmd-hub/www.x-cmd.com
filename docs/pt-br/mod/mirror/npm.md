---
url: /pt-br/mod/mirror/npm.md
---
# x mirror npm

Configurar o espelho do npm para o desenvolvimento Javascript/Typescript

## Exemplo

Listar as fontes de espelho do npm disponíveis

```sh
x mirror npm ls
```

Obter a URL da fonte de espelho atualmente usada pelo npm

```sh
x mirror npm current
```

Configurar o npm para usar a fonte de espelho da Alibaba Cloud

```sh
x mirror npm set npmmirror
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror npm ls](#x-mirror-npm-ls) | Listar as fontes de espelho disponíveis |
| [x mirror npm set](#x-mirror-npm-set) | Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a |
| [x mirror npm current](#x-mirror-npm-current) | Obter a URL da fonte de espelho atual |
| [x mirror npm unset](#x-mirror-npm-unset) | Redefinir a fonte para a oficial original |


### x mirror npm ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x mirror npm ls
```

### x mirror npm set

Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a


- **Uso**:

```sh
x mirror npm set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x mirror npm current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x mirror npm current
```

### x mirror npm unset

Redefinir a fonte para a oficial original


- **Uso**:

```sh
x mirror npm unset
```