---
url: /pt-br/mod/deepseek.md
---
# x deepseek

Usar o modelo de IA DeepSeek


::: tip
- Obtenha a chave de API da DeepSeek: https://platform.deepseek.com/api-keys
- No ambiente interativo, use `x deepseek init` para inicializar a configuração. A configuração será salva localmente.
- Execute o comando `x deepseek --cfg apikey=<apikey>` para adicionar uma chave de acesso.
:::


## Exemplo

Testar o uso do modelo DeepSeek V3

```sh
@ds "What is the history of the Great Wall?"
```

Testar o uso do modelo de raciocínio da DeepSeek

```sh
@ds --model deepseek-reasoner "How many Rs are there in the word strawberry?"
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x deepseek init](/pt-br/mod/deepseek/init.md) | Inicializar a configuração no modo interativo |
| [x deepseek --cfg](/pt-br/mod/deepseek/--cfg.md) | Gerenciar itens de configuração como apikey e model |
| [x deepseek --cur](/pt-br/mod/deepseek/--cur.md) | Gerenciamento dos valores padrão da sessão atual |
| [x deepseek b](/pt-br/mod/deepseek/b.md) | Obter o saldo atual do usuário |
