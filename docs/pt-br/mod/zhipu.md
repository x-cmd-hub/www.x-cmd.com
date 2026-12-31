---
url: /pt-br/mod/zhipu.md
---
# x zhipu

Usar o modelo de IA da Zhipu


::: tip
- Site oficial da Zhipu: https://bigmodel.cn
- Obter a chave de API da Zhipu: https://bigmodel.cn/usercenter/proj-mgmt/apikeys
- No ambiente interativo, use `x zhipu init` para inicializar a configuração. A configuração será salva localmente.
- Execute o comando `x zhipu --cfg apikey=<apikey>` para adicionar uma apikey de acesso.
:::


## Exemplo

Testar com os modelos de IA da Zhipu

```sh
@glm "What is the history of the Great Wall?"
@glm --model glm-4.7 "How many Rs are there in the word strawberry?"'

```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x zhipu init](/pt-br/mod/zhipu/init.md) | Inicializar a configuração no modo interativo |
| [x zhipu --cfg](/pt-br/mod/zhipu/--cfg.md) | Gerenciar itens de configuração como apikey e model |
| [x zhipu --cur](/pt-br/mod/zhipu/--cur.md) | Gerenciamento dos valores padrão da sessão atual |
