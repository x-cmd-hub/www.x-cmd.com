---
url: /pt-br/mod/ccmd/which.md
---
# x ccmd which

Ver o caminho do arquivo de cache para o comando especificado

## Exemplo

Exemplo: ver o caminho do cache do comando curl

```sh
x ccmd which curl
```

Exemplo: ver o caminho do cache de um comando com argumentos

```sh
x ccmd which "curl https://api.example.com"
```

## Uso

```sh
x ccmd which <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Comando e argumentos para consultar o caminho do cache |
