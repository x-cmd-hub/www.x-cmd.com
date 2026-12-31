---
url: /pt-br/mod/mirror/apt.md
---
# x mirror apt

Configurar o espelho do apt para debian/ubuntu

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror apt ls](#x-mirror-apt-ls) | Listar as fontes de espelho disponíveis |
| [x mirror apt current](#x-mirror-apt-current) | Obter a URL da fonte de espelho atual |
| [x mirror apt set](#x-mirror-apt-set) | Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a |
| [x mirror apt unset](#x-mirror-apt-unset) | Restaurando a configuração do espelho |


### x mirror apt ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x mirror apt ls
```

### x mirror apt current

Obter a URL da fonte de espelho atual


- **Uso**:

```sh
x mirror apt current
```

### x mirror apt set

Definir a fonte de espelho, selecione uma das fontes atuais e então defina-a


- **Uso**:

```sh
x mirror apt set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x mirror apt unset

Restaurando a configuração do espelho


- **Uso**:

```sh
x mirror apt unset
```