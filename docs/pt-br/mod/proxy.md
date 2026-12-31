---
url: /pt-br/mod/proxy.md
---
# x proxy

Ferramenta para configurar o proxy

## Exemplo

Definir todas as variáveis de ambiente relacionadas ao proxy como 127.0.0.1:7070

```sh
x proxy set 127.0.0.1:7070
```

Remover todas as configurações de proxy no ambiente do shell

```sh
x proxy unset
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x proxy set](/pt-br/mod/proxy/set.md) | Definir o proxy no ambiente do shell; se nenhum parâmetro for fornecido, as configurações atuais serão exibidas (como http_proxy, https_proxy) |
| [x proxy unset](/pt-br/mod/proxy/unset.md) | Remover todas as configurações de proxy no ambiente do shell |
| [x proxy ls](/pt-br/mod/proxy/ls.md) | Mostrar todas as variáveis de ambiente relacionadas ao proxy |
