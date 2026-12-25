---
url: /pt-pt/mod/zhipu.md
---
# x zhipu

Usar o modelo de IA da Zhipu


::: tip
- Site oficial da Zhipu: https://bigmodel.cn
- Obter a chave de API da Zhipu: https://bigmodel.cn/usercenter/proj-mgmt/apikeys
- No ambiente interativo, usa `x zhipu init` para inicializar a configuração. A configuração será guardada localmente.
- Executa o comando `x zhipu --cfg apikey=<apikey>` para adicionar uma apikey de acesso.
:::


## Exemplos

Testar com os modelos de IA da Zhipu

```sh
@glm "What is the history of the Great Wall?"
@glm --model glm-4.7 "How many Rs are there in the word strawberry?"'

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x zhipu init](/pt-pt/mod/zhipu/init.md) | Inicializar a configuração no modo interativo |
| [x zhipu --cfg](/pt-pt/mod/zhipu/--cfg.md) | Gerir itens de configuração como apikey e model |
| [x zhipu --cur](/pt-pt/mod/zhipu/--cur.md) | Gestão dos valores predefinidos da sessão atual |
