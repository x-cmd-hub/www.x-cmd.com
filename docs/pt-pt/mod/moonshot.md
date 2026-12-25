---
url: /pt-pt/mod/moonshot.md
---
# x moonshot

Usa os serviços de IA fornecidos pela Moonshot; o grande modelo da Moonshot chama-se Kimi


::: tip
- Obtém a chave de API da Moonshot: https://platform.moonshot.cn/console/api-keys
- Num ambiente interativo, usa `x moonshot init` para inicializar a configuração. A configuração será guardada localmente.
- Também podes executar `x moonshot --cfg apikey=<apikey>` para adicionar a chave de acesso.
:::


## Exemplos

Traduzir o conteúdo do ficheiro para chinês

```sh
x moonshot chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Traduzir o conteúdo do ficheiro para chinês (com um alias)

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



O módulo Moonshot é a ferramenta de linha de comandos para o modelo Kimi da Moonshot, movida pelo x-cmd e funcionando principalmente com posix shell, awk e curl.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x moonshot init](/pt-pt/mod/moonshot/init.md) | Inicializar a configuração no modo interativo |
| [x moonshot --cur](/pt-pt/mod/moonshot/--cur.md) | Gestão dos valores predefinidos da sessão atual |
| [x moonshot --cfg](/pt-pt/mod/moonshot/--cfg.md) | Gerir itens de configuração como apikey, etc. |
| [x moonshot chat](/pt-pt/mod/moonshot/chat.md) | Conversa com o moonshot |
| [x moonshot file](/pt-pt/mod/moonshot/file.md) | Gestão de ficheiros |
| [x moonshot balance](/pt-pt/mod/moonshot/balance.md) | Consulta do saldo da conta |
| [x moonshot model](/pt-pt/mod/moonshot/model.md) | Visualização e gestão de modelos |
