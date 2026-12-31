---
url: /pt-br/mod/grok.md
---
# x grok

Usar o modelo grok da xAI


::: tip
- Obter a chave de API da xAI: https://console.x.ai/team/default/api-keys
- No ambiente interativo você pode usar `x grok init` para inicializar a configuração. A configuração será salva localmente.
- Também é possível executar o comando `x grok --cfg apikey=<apikey>` para adicionar uma chave de acesso
- Este módulo ainda está em fase experimental pública. Se encontrar algum problema, sinta-se à vontade para abrir uma issue
:::


## Exemplo

Testar o uso do modelo grok da xAI

```sh
@grok "What is the history of the Great Wall?"
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x grok init](/pt-br/mod/grok/init.md) | Inicializar a configuração no modo interativo |
| [x grok --cfg](/pt-br/mod/grok/--cfg.md) | Gerenciar itens de configuração como apikey e modelo |
| [x grok --cur](/pt-br/mod/grok/--cur.md) | Gerenciamento dos valores padrão da sessão atual |
| [x grok model](/pt-br/mod/grok/model.md) | Visualização e gerenciamento de modelos |
