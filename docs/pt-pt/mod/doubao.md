---
url: /pt-pt/mod/doubao.md
---
# x doubao

Acede ao grande modelo Doubao através da plataforma Volcano Ark


::: tip
- Site oficial: https://www.volcengine.com/product/doubao
- Obter a chave de API do Doubao: https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
- No ambiente interativo, usa `x doubao init` para inicializar a configuração. A configuração será guardada localmente.
- Executa o comando `x doubao --cfg apikey=<apikey>` para adicionar uma chave de acesso.
:::


## Exemplos

Testar com o modelo de linguagem Doubao

```sh
@doubao "What is the history of the Great Wall?"
```

Testar com o modelo Doubao doubao-seed-1-8-251228

```sh
@doubao --model doubao-seed-1-8-251228 "How many Rs are there in the word strawberry?"
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x doubao init](/pt-pt/mod/doubao/init.md) | Inicializar a configuração no modo interativo |
| [x doubao --cfg](/pt-pt/mod/doubao/--cfg.md) | Gerir itens de configuração como apikey e model |
| [x doubao --cur](/pt-pt/mod/doubao/--cur.md) | gestão dos valores predefinidos da sessão atual |
