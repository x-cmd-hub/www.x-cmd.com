---
url: /pt-br/mod/mirror/gem.md
---
# x mirror gem

Configurar o espelho do gem para o desenvolvimento Ruby

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror gem ls](#x-mirror-gem-ls) | Listar as fontes de espelho disponíveis |
| [x mirror gem current](#x-mirror-gem-current) | Obter a URL da fonte de espelho atual |
| [x mirror gem set](#x-mirror-gem-set) | Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a |
| [x mirror gem unset](#x-mirror-gem-unset) | Redefinir a fonte para a oficial original |


### x mirror gem ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x mirror gem ls
```

### x mirror gem current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x mirror gem current
```

### x mirror gem set

Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a


- **Uso**:

```sh
x mirror gem set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x mirror gem unset

Redefinir a fonte para a oficial original


- **Uso**:

```sh
x mirror gem unset
```