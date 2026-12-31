---
url: /pt-br/mod/apt/mirror.md
---
# x apt mirror

Definir o espelho do apt para Debian/Ubuntu

## Exemplo

Definir a fonte do espelho apt como o espelho da Universidade Tsinghua (TUNA)

```sh
x apt mirror set tuna
```

Listar as fontes de espelho disponíveis

```sh
x apt mirror ls
```

Restaurar a configuração do espelho

```sh
x apt mirror unset
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x apt mirror ls](#x-apt-mirror-ls) | Listar as fontes de espelho disponíveis |
| [x apt mirror current](#x-apt-mirror-current) | Obter a url da fonte de espelho atual |
| [x apt mirror set](#x-apt-mirror-set) | Definir a fonte de espelho: selecione uma das fontes atuais e depois defina-a |
| [x apt mirror unset](#x-apt-mirror-unset) | Restaurar a configuração do espelho |


### x apt mirror ls

Listar as fontes de espelho disponíveis


- **Uso**:

```sh
x apt mirror ls
```

### x apt mirror current

Obter a url da fonte de espelho atual


- **Uso**:

```sh
x apt mirror current
```

### x apt mirror set

Definir a fonte de espelho: selecione uma das fontes atuais e depois defina-a


- **Uso**:

```sh
x apt mirror set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome da fonte de espelho |


### x apt mirror unset

Restaurar a configuração do espelho


- **Uso**:

```sh
x apt mirror unset
```