---
url: /pt-pt/mod/mistral.md
---
# x mistral

Usar os serviços de IA fornecidos pela Mistral


::: tip
- Obter a chave de API do mistral: https://console.mistral.ai/api-keys/
- Num ambiente interativo, usa `x mistral init` para inicializar a configuração. A configuração será guardada localmente.
- Executa o comando `x mistral --cfg apikey=<apikey>` para adicionar uma chave de API.
:::


## Exemplos

Traduzir o conteúdo do ficheiro para chinês

```sh
x mistral chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Traduzir o conteúdo do ficheiro para chinês (com um alias)

```sh
@mistral --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Listar todos os modelos

```sh
x mistral model ls
```
## Introdução

O módulo Mistral é o cliente de linha de comandos para os grandes modelos da Mistral, movido pelo x-cmd e funcionando principalmente com posix shell, awk e curl.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mistral init](/pt-pt/mod/mistral/init.md) | Inicializar a configuração no modo interativo |
| [x mistral --cur](/pt-pt/mod/mistral/--cur.md) | Gestão dos valores predefinidos da sessão atual |
| [x mistral --cfg](/pt-pt/mod/mistral/--cfg.md) | Gerir itens de configuração como apikey, etc. |
| [x mistral chat](/pt-pt/mod/mistral/chat.md) | Conversar com o mistral |
| [x mistral model](/pt-pt/mod/mistral/model.md) | Visualização e gestão de modelos |
