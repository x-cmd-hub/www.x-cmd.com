---
url: /pt-br/mod/mistral.md
---
# x mistral

Usar os serviços de IA fornecidos pela Mistral


::: tip
- Obter a chave de API do mistral: https://console.mistral.ai/api-keys/
- Em um ambiente interativo, use `x mistral init` para inicializar a configuração. A configuração será salva localmente.
- Execute o comando `x mistral --cfg apikey=<apikey>` para adicionar uma chave de API.
:::


## Exemplo

Traduzir o conteúdo do arquivo para chinês

```sh
x mistral chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Traduzir o conteúdo do arquivo para chinês（usando um alias）

```sh
@mistral --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Listar todos os modelos

```sh
x mistral model ls
```
## Introdução

O módulo Mistral é o cliente de linha de comando para os grandes modelos da Mistral, movido pelo x-cmd e funcionando principalmente com posix shell, awk e curl.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mistral init](/pt-br/mod/mistral/init.md) | Inicializar a configuração no modo interativo |
| [x mistral --cur](/pt-br/mod/mistral/--cur.md) | Gerenciamento dos valores padrão da sessão atual |
| [x mistral --cfg](/pt-br/mod/mistral/--cfg.md) | Gerenciar itens de configuração como apikey, etc. |
| [x mistral chat](/pt-br/mod/mistral/chat.md) | Conversar com o mistral |
| [x mistral model](/pt-br/mod/mistral/model.md) | Visualização e gerenciamento de modelos |
