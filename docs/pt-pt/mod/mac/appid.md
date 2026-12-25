---
url: /pt-pt/mod/mac/appid.md
---
# x mac appid

Listar todas as aplicações instaladas no diretório /Applications com os respetivos App ID

## Exemplos

Listar as aplicações instaladas no diretório /Applications

```sh
x mac appid ls
```

Encontrar o App ID do Docker Desktop

```sh
x mac appid get Docker.app
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac appid ls](#x-mac-appid-ls) | Listar os App IDs de todas as aplicações |
| [x mac appid get](#x-mac-appid-get) | Obter o App ID de uma aplicação específica |


### x mac appid ls

Listar os App IDs de todas as aplicações


- **Utilização**:

```sh
x mac appid ls
```

### x mac appid get

Obter o App ID de uma aplicação específica


- **Utilização**:

```sh
x mac appid get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da aplicação |
