---
url: /pt-br/mod/mirror/pip.md
---
# x mirror pip

Configurar o espelho do pip para o desenvolvimento Python

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror pip ls](#x-mirror-pip-ls) | Listar as fontes de espelho disponíveis |
| [x mirror pip set](#x-mirror-pip-set) | Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a |
| [x mirror pip current](#x-mirror-pip-current) | Obter a URL da fonte de espelho atual |
| [x mirror pip unset](#x-mirror-pip-unset) | Redefinir a fonte para a oficial original |


### x mirror pip ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x mirror pip ls
```

### x mirror pip set

Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a


- **Uso**:

```sh
x mirror pip set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x mirror pip current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x mirror pip current
```

### x mirror pip unset

Redefinir a fonte para a oficial original


- **Uso**:

```sh
x mirror pip unset
```