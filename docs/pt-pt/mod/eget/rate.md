---
url: /pt-pt/mod/eget/rate.md
---
# x eget rate

Mostrar o limite de taxa da API do GitHub


::: tip Apenas o GitHub é suportado — api.github.com fornece um endpoint /rate_limit que retorna a cota restante.
GitLab / Codeberg só relatam o limite de taxa por cabeçalhos HTTP em cada resposta, sem endpoint de consulta independente, portanto não são suportados.

Autenticação via EGET_GITHUB_TOKEN / GITHUB_TOKEN.
:::


## Exemplos

Mostrar o limite de taxa da API do GitHub (restante / limite / hora de redefinição)

```sh
x eget rate
```

Nome curto equivalente ao github padrão

```sh
x eget rate gh
```

## Utilização

```sh
x eget rate
```