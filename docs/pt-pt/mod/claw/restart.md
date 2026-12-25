---
url: /pt-pt/mod/claw/restart.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> restart

Reiniciar o serviço em segundo plano do x claw e voltar a conectar as plataformas IM


::: tip Reinicia o daemon x-claw-service e restaura todas as ligações IM ativas.
Se nenhuma conversa IM estiver ativa, nenhuma plataforma será conectada automaticamente.

Usa `x claw connect <im>` / `x claw disconnect <im>` para gerir as ligações.
:::


## Exemplos

Cenário: reiniciar o serviço e restaurar as ligações IM ativas

```sh
x claw restart
```

Cenário: reiniciar o gateway após alterações de configuração

```sh
x claw restart
```

## Utilização

```sh
x claw restart
```