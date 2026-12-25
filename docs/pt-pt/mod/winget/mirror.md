---
url: /pt-pt/mod/winget/mirror.md
---
# x winget mirror

Gerir a fonte de espelho do winget

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x winget mirror set](#x-winget-mirror-set) | Definir a fonte de espelho do winget |
| [x winget mirror unset](#x-winget-mirror-unset) | Remover a definição da fonte de espelho |
| [x winget mirror ls](#x-winget-mirror-ls) | Listar todas as fontes de espelho disponíveis para o winget |
| [x winget mirror current](#x-winget-mirror-current) | Mostrar a fonte de espelho atual do winget |


### x winget mirror set

Definir a fonte de espelho do winget


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x winget mirror set ustc](#x-winget-mirror-set-ustc) | Definir a fonte de espelho USTC, que substituirá a fonte "ustc" |


### x winget mirror set ustc

Definir a fonte de espelho USTC, que substituirá a fonte "ustc"


- **Utilização**:

```sh
x winget mirror set ustc
```

### x winget mirror unset

Remover a definição da fonte de espelho


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x winget mirror unset ustc](#x-winget-mirror-unset-ustc) | Repor a fonte de espelho USTC |
| [x winget mirror unset all](#x-winget-mirror-unset-all) | Forçar a reposição de todas as fontes de espelho |


### x winget mirror unset ustc

Repor a fonte de espelho USTC


- **Utilização**:

```sh
x winget mirror unset ustc
```

### x winget mirror unset all

Forçar a reposição de todas as fontes de espelho


- **Utilização**:

```sh
x winget mirror unset all
```

### x winget mirror ls

Listar todas as fontes de espelho disponíveis para o winget


- **Utilização**:

```sh
x winget mirror ls
```

### x winget mirror current

Mostrar a fonte de espelho atual do winget


- **Utilização**:

```sh
x winget mirror current
```