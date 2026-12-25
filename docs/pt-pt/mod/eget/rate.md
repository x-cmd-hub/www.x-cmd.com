---
url: /pt-pt/mod/eget/rate.md
---
# x eget rate

Mostrar o limite de pedidos da API do GitHub


::: tip Apenas o GitHub é suportado — o api.github.com fornece um endpoint /rate_limit que devolve a quota restante.
GitLab / Codeberg só comunicam o limite de pedidos através de cabeçalhos HTTP em cada resposta, sem endpoint de consulta independente, pelo que não são suportados.

Autenticação através de EGET_GITHUB_TOKEN / GITHUB_TOKEN.
:::


## Exemplos

Mostrar o limite de pedidos da API do GitHub (restante / limite / hora de reposição)

```sh
x eget rate
```

Nome curto equivalente ao github predefinido

```sh
x eget rate gh
```

## Utilização

```sh
x eget rate
```