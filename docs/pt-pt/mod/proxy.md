---
url: /pt-pt/mod/proxy.md
---
# x proxy

Ferramenta para configurar o proxy

## Exemplos

Definir todas as variáveis de ambiente relacionadas com o proxy como 127.0.0.1:7070

```sh
x proxy set 127.0.0.1:7070
```

Remover todas as configurações de proxy no ambiente da shell

```sh
x proxy unset
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x proxy set](/pt-pt/mod/proxy/set.md) | Definir o proxy no ambiente da shell; se não for fornecido nenhum parâmetro, são apresentadas as configurações atuais (como http_proxy, https_proxy) |
| [x proxy unset](/pt-pt/mod/proxy/unset.md) | Remover todas as configurações de proxy no ambiente da shell |
| [x proxy ls](/pt-pt/mod/proxy/ls.md) | Mostrar todas as variáveis de ambiente relacionadas com o proxy |
