---
url: /pt-br/mod/moonshot.md
---
# x moonshot

Use os serviços de IA fornecidos pela Moonshot, o grande modelo da Moonshot chama-se Kimi


::: tip
- Obtenha a chave de API da Moonshot: https://platform.moonshot.cn/console/api-keys
- Em um ambiente interativo, use `x moonshot init` para inicializar a configuração. A configuração será salva localmente.
- Você também pode executar `x moonshot --cfg apikey=<apikey>` para adicionar a chave de acesso.
:::


## Exemplo

Traduzir o conteúdo do arquivo para chinês

```sh
x moonshot chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Traduzir o conteúdo do arquivo para chinês (usando um alias)

```sh
@kimi --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Calcular o número de tokens consumidos

```sh
x moonshot chat request --count --file ./abstract.cn.md "Translate to chinese"
```

Listar todos os modelos

```sh
x moonshot model ls
```
## Introdução



O módulo Moonshot é a ferramenta de linha de comando para o modelo Kimi da Moonshot, movida pelo x-cmd e funcionando principalmente com posix shell, awk e curl.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x moonshot init](/pt-br/mod/moonshot/init.md) | Inicializar a configuração no modo interativo |
| [x moonshot --cur](/pt-br/mod/moonshot/--cur.md) | Gerenciamento dos valores padrão da sessão atual |
| [x moonshot --cfg](/pt-br/mod/moonshot/--cfg.md) | Gerenciar itens de configuração como apikey, etc. |
| [x moonshot chat](/pt-br/mod/moonshot/chat.md) | Converse com o moonshot |
| [x moonshot file](/pt-br/mod/moonshot/file.md) | Gerenciamento de arquivos |
| [x moonshot balance](/pt-br/mod/moonshot/balance.md) | Consulta do saldo da conta |
| [x moonshot model](/pt-br/mod/moonshot/model.md) | Visualização e gerenciamento de modelos |
