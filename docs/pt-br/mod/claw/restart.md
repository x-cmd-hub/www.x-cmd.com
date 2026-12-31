---
url: /pt-br/mod/claw/restart.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> restart

Reiniciar o serviço em segundo plano do x claw e reconectar as plataformas IM


::: tip Reinicie o daemon x-claw-service e restaure todas as conexões IM ativas.
Se nenhum chat IM estiver ativo, nenhuma plataforma será conectada automaticamente.

Use `x claw connect <im>` / `x claw disconnect <im>` para gerenciar as conexões.
:::


## Exemplo

Cenário: reiniciar o serviço e restaurar as conexões IM ativas

```sh
x claw restart
```

Cenário: reiniciar o gateway após alterações de configuração

```sh
x claw restart
```

## Uso

```sh
x claw restart
```