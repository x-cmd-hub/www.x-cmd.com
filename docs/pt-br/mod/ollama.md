---
url: /pt-br/mod/ollama.md
---
# x ollama

O cliente de linha de comando do Ollama, uma estrutura de código aberto para executar grandes modelos de linguagem localmente.

## Exemplo

UI interativa para visualizar e baixar modelos remotos

```sh
x ollama la
```

Ver modelos baixados localmente

```sh
x ollama ls
```

Traduzir o conteúdo do arquivo para chinês (usando alias)

```sh
@o --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Conversação baseada no conteúdo da Wikipedia sobre o CentOS

```sh
x wkp extract CentOS | @o
```

Traduzir o conteúdo do arquivo para chinês

```sh
x ollama chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Instalar ollama

```sh
x ollama install
```

Baixar o modelo mistral

```sh
x ollama pull mistral
```
## Introdução



O módulo x ollama é um cliente de linha de comando para o Ollama, um framework de código aberto para implantar modelos de linguagem grandes localmente, impulsionado por x-cmd e implementado principalmente com Posix Shell, AWK e Curl.

## Uso

```sh
x ollama [FLAGS] [SUB_COMMAND]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--help`, `-h` | Ajuda para ollama |
| `--version`, `-v` | Mostrar informações de versão |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ollama init](/pt-br/mod/ollama/init.md) | Inicializar a configuração no modo interativo |
| [x ollama --cfg](/pt-br/mod/ollama/--cfg.md) | Gerenciar a configuração do modelo |
| [x ollama chat](/pt-br/mod/ollama/chat.md) | Conversar com o modelo |
| [x ollama install](/pt-br/mod/ollama/install.md) | Instalar ollama |
| [x ollama uninstall](/pt-br/mod/ollama/uninstall.md) | Desinstalar ollama |
| [x ollama serve](/pt-br/mod/ollama/serve.md) | Iniciar ollama |
| [x ollama create](/pt-br/mod/ollama/create.md) | Criar um modelo a partir de um Modelfile |
| [x ollama la](/pt-br/mod/ollama/la.md) | UI interativa para visualizar e gerenciar modelos remotos |
| [x ollama show](/pt-br/mod/ollama/show.md) | Mostrar informações de um modelo |
| [x ollama run](/pt-br/mod/ollama/run.md) | Executar um modelo |
| [x ollama pull](/pt-br/mod/ollama/pull.md) | Extrair um modelo de um registro |
| [x ollama push](/pt-br/mod/ollama/push.md) | Enviar um modelo para um registro |
| [x ollama help](/pt-br/mod/ollama/help.md) | Ajuda sobre qualquer comando |
| [x ollama ls](/pt-br/mod/ollama/ls.md) | Ver modelos baixados localmente |
| [x ollama cp](/pt-br/mod/ollama/cp.md) | Copiar um modelo |
| [x ollama rm](/pt-br/mod/ollama/rm.md) | Remover um modelo |
