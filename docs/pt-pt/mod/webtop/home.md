---
url: /pt-pt/mod/webtop/home.md
---
# x webtop home

Gestão do mapeamento do diretório HOME para o contentor webtop

## Exemplos

Mostra-me o caminho mapeado para o diretório HOME do contentor webtop

```sh
x webtop home get
```

Ir para o diretório HOME mapeado no contentor x-webtop-40000

```sh
x webtop home cd x-webtop-40000
```

Eliminar o mapeamento do diretório HOME do contentor x-webtop-40000

```sh
x webtop home rm x-webtop-40000
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x webtop home get](#x-webtop-home-get) | Mostra-me o caminho mapeado para o diretório HOME do contentor webtop |
| [x webtop home cd](#x-webtop-home-cd) | Ir para o diretório HOME mapeado no contentor webtop |
| [x webtop home ls](#x-webtop-home-ls) | Verifica o diretório HOME mapeado no contentor webtop (as aplicações interativas estão ativadas por predefinição) |
| [x webtop home rm](#x-webtop-home-rm) | Remover o mapeamento do diretório HOME do contentor webtop |


### x webtop home get

Mostra-me o caminho mapeado para o diretório HOME do contentor webtop


- **Utilização**:

```sh
x webtop home get
```

### x webtop home cd

Ir para o diretório HOME mapeado no contentor webtop


- **Utilização**:

```sh
x webtop home cd <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Contentores webtop |


### x webtop home ls

Verifica o diretório HOME mapeado no contentor webtop (as aplicações interativas estão ativadas por predefinição)


- **Utilização**:

```sh
x webtop home ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--app` | Ativar a aplicação interativa |
| `--raw` | Mostrar os dados originais |


### x webtop home rm

Remover o mapeamento do diretório HOME do contentor webtop


- **Utilização**:

```sh
x webtop home rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Contentores webtop |
