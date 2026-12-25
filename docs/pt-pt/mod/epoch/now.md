---
url: /pt-pt/mod/epoch/now.md
---
# x epoch now

Verificar se um timestamp está dentro de uma duração em relação a agora (requer --le e/ou --ge)


::: tip
O cron está a ser executado com demasiada frequência? No teu script, `x epoch now --le 1m $(cat ts.txt)` sai com 1 se não estiver dentro do último minuto
:::

::: tip
Epoch inteiro usa precisão de segundos; epoch fracionário (ex. 1710000000.123) usa automaticamente precisão de milissegundos, e is também o deteta
:::


## Exemplos

Exemplo: verificar se o timestamp é dos últimos 5 minutos (verificação típica de expiração de token)

```sh
x epoch now --le 5m 1710000000
```

Exemplo: verificar se o timestamp tem entre 10 minutos e 1 hora

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Exemplo: verificar o TTL de 30 dias no timestamp da cache do utilizador

```sh
x epoch now --le 30d -f "$HOME/.local/cache/myapp.start.epoch"
```

## Utilização

```sh
x epoch now
```