---
url: /pt-pt/mod/mirror/apt.md
---
# x mirror apt

Configurar o espelho do apt para debian/ubuntu

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mirror apt ls](#x-mirror-apt-ls) | Listar as fontes de mirror disponíveis |
| [x mirror apt current](#x-mirror-apt-current) | Obter o URL da fonte de espelho atual |
| [x mirror apt set](#x-mirror-apt-set) | Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a |
| [x mirror apt unset](#x-mirror-apt-unset) | A restaurar a configuração do espelho |


### x mirror apt ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x mirror apt ls
```

### x mirror apt current

Obter o URL da fonte de espelho atual


- **Utilização**:

```sh
x mirror apt current
```

### x mirror apt set

Definir a fonte de espelho, seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x mirror apt set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x mirror apt unset

A restaurar a configuração do espelho


- **Utilização**:

```sh
x mirror apt unset
```