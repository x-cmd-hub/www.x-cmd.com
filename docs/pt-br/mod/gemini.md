---
url: /pt-br/mod/gemini.md
---
# x gemini

Usar modelos do Gemini AI


::: tip
- Obter a chave de API do Gemini: https://aistudio.google.com/app/api-keys
- No ambiente interativo, use `x gemini init` para inicializar a configuração. A configuração será salva localmente.
- Execute o comando `x gemini --cfg apikey=<apikey>` para adicionar uma chave de acesso.
- Pode ser usado rapidamente pelo comando @gemini
- Observação: o módulo gemini do x-cmd (incluindo @gemini) tem como base a API do Gemini, e não o gemini-cli oficial do Google. Para usar a CLI oficial, execute `x env use gemini-cli` e então use o comando `gemini`
:::


## Exemplo

Gerar mensagens de commit do Git

```sh
git diff | @gemini generate a suitable Git commit message that follows the Conventional Commits format
```

Traduzir o conteúdo do arquivo para chinês (usando alias)

```sh
@gemini --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Carregar uma imagem para a IA e gerar conteúdo (usando alias)

```sh
@gemini --file pic.jpg  what is it
```

Traduzir o conteúdo do arquivo para chinês

```sh
x gemini chat request --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Calcular o número de tokens consumidos

```sh
x gemini chat request --count --file ./abstract.en.md Translate to chinese
```

Listar todos os modelos

```sh
x gemini model ls
```

Conversar com base no conteúdo da Wikipédia sobre o CentOS

```sh
x wkp extract CentOS | @gemini
```
## Introdução

O módulo Gemini é a ferramenta de linha de comando para o grande modelo Gemini do Google, movida pelo x-cmd e funcionando principalmente com posix shell, awk e curl.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gemini init](/pt-br/mod/gemini/init.md) | Inicializar a configuração no modo interativo |
| [x gemini --cfg](/pt-br/mod/gemini/--cfg.md) | Gerenciar itens de configuração como apikey, etc. |
| [x gemini --cur](/pt-br/mod/gemini/--cur.md) | Gerenciamento de valores padrão da sessão atual |
| [x gemini model](/pt-br/mod/gemini/model.md) | Obter informações do modelo |
| [x gemini chat](/pt-br/mod/gemini/chat.md) | Conversar com o gemini |
| [x gemini gg](/pt-br/mod/gemini/gg.md) | Chamar a ferramenta de Pesquisa do Google no Gemini AI, sem gerar por padrão a URL da fonte do resultado da pesquisa |
| [x gemini cli](/pt-br/mod/gemini/cli.md) | Usando a CLI do Gemini oficialmente lançada pelo Google |
