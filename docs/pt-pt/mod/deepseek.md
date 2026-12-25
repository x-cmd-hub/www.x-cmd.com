---
url: /pt-pt/mod/deepseek.md
---
# x deepseek

Usar o modelo de IA DeepSeek


::: tip
- Obtém a chave de API da DeepSeek: https://platform.deepseek.com/api-keys
- No ambiente interativo, usa `x deepseek init` para inicializar a configuração. A configuração será guardada localmente.
- Executa o comando `x deepseek --cfg apikey=<apikey>` para adicionar uma chave de acesso.
:::


## Exemplos

Testar o uso do modelo DeepSeek V3

```sh
@ds "What is the history of the Great Wall?"
```

Testar o uso do modelo de raciocínio da DeepSeek

```sh
@ds --model deepseek-reasoner "How many Rs are there in the word strawberry?"
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x deepseek init](/pt-pt/mod/deepseek/init.md) | Inicializar a configuração no modo interativo |
| [x deepseek --cfg](/pt-pt/mod/deepseek/--cfg.md) | Gerir itens de configuração como apikey e model |
| [x deepseek --cur](/pt-pt/mod/deepseek/--cur.md) | Gestão dos valores predefinidos da sessão atual |
| [x deepseek b](/pt-pt/mod/deepseek/b.md) | Obter o saldo atual do utilizador |
