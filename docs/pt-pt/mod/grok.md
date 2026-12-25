---
url: /pt-pt/mod/grok.md
---
# x grok

Usar o modelo grok da xAI


::: tip
- Obter a chave de API da xAI: https://console.x.ai/team/default/api-keys
- No ambiente interativo podes usar `x grok init` para inicializar a configuração. A configuração será guardada localmente.
- Também é possível executar o comando `x grok --cfg apikey=<apikey>` para adicionar uma chave de acesso
- Este módulo ainda está em fase experimental pública. Se encontrares algum problema, não hesites em abrir uma issue
:::


## Exemplos

Testar o uso do modelo grok da xAI

```sh
@grok "What is the history of the Great Wall?"
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x grok init](/pt-pt/mod/grok/init.md) | Inicializar a configuração no modo interativo |
| [x grok --cfg](/pt-pt/mod/grok/--cfg.md) | Gerir itens de configuração como apikey e modelo |
| [x grok --cur](/pt-pt/mod/grok/--cur.md) | Gestão dos valores predefinidos da sessão atual |
| [x grok model](/pt-pt/mod/grok/model.md) | Visualização e gestão de modelos |
