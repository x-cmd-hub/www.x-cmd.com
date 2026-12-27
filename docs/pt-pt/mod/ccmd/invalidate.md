---
url: /pt-pt/mod/ccmd/invalidate.md
---
# x ccmd invalidate

Invalidar o cache do comando especificado, será regenerado na próxima execução

## Exemplos

Exemplo: limpar o cache do comando curl

```sh
x ccmd invalidate curl
```

Exemplo: limpar o cache de um comando específico com argumentos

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
| `#n` | Comando e argumentos para invalidar o cache |
