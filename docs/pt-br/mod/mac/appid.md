---
url: /pt-br/mod/mac/appid.md
---
# x mac appid

Listar todos os aplicativos instalados no diretório /Applications com seus respectivos App ID

## Exemplo

Listar os aplicativos instalados no diretório /Applications

```sh
x mac appid ls
```

Encontrar o App ID do Docker Desktop

```sh
x mac appid get Docker.app
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac appid ls](#x-mac-appid-ls) | Listar os App IDs de todos os aplicativos |
| [x mac appid get](#x-mac-appid-get) | Obter o App ID de um aplicativo específico |


### x mac appid ls

Listar os App IDs de todos os aplicativos


- **Uso**:

```sh
x mac appid ls
```

### x mac appid get

Obter o App ID de um aplicativo específico


- **Uso**:

```sh
x mac appid get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do aplicativo |
