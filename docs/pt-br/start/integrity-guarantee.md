---
url: /pt-br/start/integrity-guarantee.md
---

# Usamos `hashsum` para garantir a integridade do código de cada versão

```sh
{
    x sha512 "$___X_CMD_ROOT_CODE/X"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/mod"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/adv"
} | x sha512
```

Esse valor define a soma da versão atual. Ele pode ser comparado com o arquivo version_sum no diretório `$___X_CMD_ROOT_METADATA`. Se for inconsistente, significa que o código da versão atual foi adulterado.

Você também pode verificar diretamente a integridade da versão atual com `x version verify`.
