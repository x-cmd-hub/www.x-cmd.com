---
url: /pt-br/mod/epoch/now.md
---
# x epoch now

Verificar se um carimbo de data/hora está dentro de uma duração em relação a agora (requer --le e/ou --ge)


::: tip
O cron está rodando com frequência demais? No seu script, `x epoch now --le 1m $(cat ts.txt)` sai com 1 se não estiver dentro do último minuto
:::

::: tip
Epoch inteiro usa precisão de segundos; epoch fracionário (ex. 1710000000.123) usa automaticamente precisão de milissegundos, e is também detecta isso
:::


## Exemplo

Exemplo: verificar se o carimbo de data/hora é dos últimos 5 minutos (checagem típica de expiração de token)

```sh
x epoch now --le 5m 1710000000
```

Exemplo: verificar se o carimbo de data/hora tem entre 10 minutos e 1 hora

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Exemplo: verificar o TTL de 30 dias no carimbo de data/hora do cache do usuário

```sh
x epoch now --le 30d -f "$HOME/.local/cache/myapp.start.epoch"
```

## Uso

```sh
x epoch now
```