---
url: /pt-br/mod/webtop/home.md
---
# x webtop home

Gerenciamento do mapeamento do diretório HOME para o contêiner webtop

## Exemplo

Mostre-me o caminho mapeado para o diretório HOME do contêiner webtop

```sh
x webtop home get
```

Ir para o diretório HOME mapeado no contêiner x-webtop-40000

```sh
x webtop home cd x-webtop-40000
```

Excluir o mapeamento do diretório HOME do contêiner x-webtop-40000

```sh
x webtop home rm x-webtop-40000
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x webtop home get](#x-webtop-home-get) | Mostre-me o caminho mapeado para o diretório HOME do contêiner webtop |
| [x webtop home cd](#x-webtop-home-cd) | Ir para o diretório HOME mapeado no contêiner webtop |
| [x webtop home ls](#x-webtop-home-ls) | Verifique o diretório HOME mapeado no contêiner webtop (os aplicativos interativos são habilitados por padrão) |
| [x webtop home rm](#x-webtop-home-rm) | Remover o mapeamento do diretório HOME do contêiner webtop |


### x webtop home get

Mostre-me o caminho mapeado para o diretório HOME do contêiner webtop


- **Uso**:

```sh
x webtop home get
```

### x webtop home cd

Ir para o diretório HOME mapeado no contêiner webtop


- **Uso**:

```sh
x webtop home cd <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Contêineres webtop |


### x webtop home ls

Verifique o diretório HOME mapeado no contêiner webtop (os aplicativos interativos são habilitados por padrão)


- **Uso**:

```sh
x webtop home ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--app` | Ativar o aplicativo interativo |
| `--raw` | Mostrar os dados originais |


### x webtop home rm

Remover o mapeamento do diretório HOME do contêiner webtop


- **Uso**:

```sh
x webtop home rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Contêineres webtop |
