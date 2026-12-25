---
url: /pt-pt/mod/ccmd/which.md
---
# x ccmd which

Ver o caminho do ficheiro de cache para o comando especificado

## Exemplos

Exemplo: ver o caminho da cache do comando curl

```sh
x ccmd which curl
```

Exemplo: ver o caminho da cache de um comando com argumentos

```sh
x ccmd which "curl https://api.example.com"
```

## Utilização

```sh
x ccmd which <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Comando e argumentos para consultar o caminho da cache |
