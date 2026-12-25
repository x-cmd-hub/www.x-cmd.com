---
url: /pt-pt/mod/gemini.md
---
# x gemini

Usar modelos do Gemini AI


::: tip
- Obter a chave de API do Gemini: https://aistudio.google.com/app/api-keys
- No ambiente interativo, usa `x gemini init` para inicializar a configuração. A configuração será guardada localmente.
- Executa o comando `x gemini --cfg apikey=<apikey>` para adicionar uma chave de acesso.
- Pode ser usado rapidamente através do comando @gemini
- Nota: o módulo gemini do x-cmd (incluindo @gemini) baseia-se na API do Gemini, e não no gemini-cli oficial da Google. Para usar a CLI oficial, executa `x env use gemini-cli` e depois usa o comando `gemini`
:::


## Exemplos

Gerar mensagens de commit do Git

```sh
git diff | @gemini generate a suitable Git commit message that follows the Conventional Commits format
```

Traduzir o conteúdo do ficheiro para chinês (usando alias)

```sh
@gemini --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Carregar uma imagem para a IA e gerar conteúdo (usando alias)

```sh
@gemini --file pic.jpg  what is it
```

Traduzir o conteúdo do ficheiro para chinês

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

O módulo Gemini é a ferramenta de linha de comandos para o grande modelo Gemini do Google, movida pelo x-cmd e funcionando principalmente com posix shell, awk e curl.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gemini init](/pt-pt/mod/gemini/init.md) | Inicializar a configuração no modo interativo |
| [x gemini --cfg](/pt-pt/mod/gemini/--cfg.md) | Gerir itens de configuração como apikey, etc. |
| [x gemini --cur](/pt-pt/mod/gemini/--cur.md) | Gestão dos valores predefinidos da sessão atual |
| [x gemini model](/pt-pt/mod/gemini/model.md) | Obter informações do modelo |
| [x gemini chat](/pt-pt/mod/gemini/chat.md) | Conversar com o gemini |
| [x gemini gg](/pt-pt/mod/gemini/gg.md) | Chamar a ferramenta de Pesquisa do Google no Gemini AI, sem gerar por defeito o URL da fonte do resultado da pesquisa |
| [x gemini cli](/pt-pt/mod/gemini/cli.md) | Utilizar a CLI do Gemini lançada oficialmente pela Google |
