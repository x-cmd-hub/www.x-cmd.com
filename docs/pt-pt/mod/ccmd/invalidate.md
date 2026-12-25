---
url: /pt-pt/mod/ccmd/invalidate.md
---
# x ccmd invalidate

Invalidar a cache do comando especificado, será regenerada na próxima execução

## Exemplos

Exemplo: limpar a cache do comando curl

```sh
x ccmd invalidate curl
```

Exemplo: limpar a cache de um comando específico com argumentos

```sh
x ccmd invalidate "curl https://api.example.com"
```

## Utilização

```sh
x ccmd invalidate|- <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Comando e argumentos para invalidar a cache |
