---
url: /pt-br/mod/doubao.md
---
# x doubao

Acesse o grande modelo Doubao pela plataforma Volcano Ark


::: tip
- Site oficial: https://www.volcengine.com/product/doubao
- Obter a chave de API do Doubao: https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
- No ambiente interativo, use `x doubao init` para inicializar a configuração. A configuração será salva localmente.
- Execute o comando `x doubao --cfg apikey=<apikey>` para adicionar uma chave de acesso.
:::


## Exemplo

Testar usando o modelo de linguagem Doubao

```sh
@doubao "What is the history of the Great Wall?"
```

Testar usando o modelo Doubao doubao-seed-1-8-251228

```sh
@doubao --model doubao-seed-1-8-251228 "How many Rs are there in the word strawberry?"
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x doubao init](/pt-br/mod/doubao/init.md) | Inicializar a configuração no modo interativo |
| [x doubao --cfg](/pt-br/mod/doubao/--cfg.md) | Gerenciar itens de configuração como apikey e model |
| [x doubao --cur](/pt-br/mod/doubao/--cur.md) | gerenciamento dos valores padrão da sessão atual |
