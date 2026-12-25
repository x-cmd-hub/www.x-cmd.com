---
url: /pt-pt/mod/apt/mirror.md
---
# x apt mirror

Definir o mirror do apt para Debian/Ubuntu

## Exemplos

Definir o mirror da Universidade Tsinghua (TUNA) como fonte de mirror do apt

```sh
x apt mirror set tuna
```

Listar as fontes de mirror disponíveis

```sh
x apt mirror ls
```

Restaurar a configuração do mirror

```sh
x apt mirror unset
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x apt mirror ls](#x-apt-mirror-ls) | Listar as fontes de mirror disponíveis |
| [x apt mirror current](#x-apt-mirror-current) | Obter o url da fonte de mirror atual |
| [x apt mirror set](#x-apt-mirror-set) | Definir a fonte de mirror: seleciona uma das fontes atuais e depois define-a |
| [x apt mirror unset](#x-apt-mirror-unset) | Restaurar a configuração do mirror |


### x apt mirror ls

Listar as fontes de mirror disponíveis


- **Utilização**:

```sh
x apt mirror ls
```

### x apt mirror current

Obter o url da fonte de mirror atual


- **Utilização**:

```sh
x apt mirror current
```

### x apt mirror set

Definir a fonte de mirror: seleciona uma das fontes atuais e depois define-a


- **Utilização**:

```sh
x apt mirror set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de mirror |


### x apt mirror unset

Restaurar a configuração do mirror


- **Utilização**:

```sh
x apt mirror unset
```