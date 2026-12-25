---
url: /pt-pt/mod/ollama.md
---
# x ollama

O cliente de linha de comandos do Ollama, uma estrutura de código aberto para executar grandes modelos de linguagem localmente.

## Exemplos

UI interativa para visualizar e descarregar modelos remotos

```sh
x ollama la
```

Ver modelos descarregados localmente

```sh
x ollama ls
```

Traduzir o conteúdo do ficheiro para chinês (usando alias)

```sh
@o --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Conversação baseada no conteúdo da Wikipedia sobre o CentOS

```sh
x wkp extract CentOS | @o
```

Traduzir o conteúdo do ficheiro para chinês

```sh
x ollama chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Instalar ollama

```sh
x ollama install
```

Descarregar o modelo mistral

```sh
x ollama pull mistral
```
## Introdução



O módulo x ollama é um cliente de linha de comandos para o Ollama, um framework de código aberto para implantar modelos de linguagem grandes localmente, impulsionado por x-cmd e implementado principalmente com Posix Shell, AWK e Curl.

## Utilização

```sh
x ollama [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--help`, `-h` | Ajuda para ollama |
| `--version`, `-v` | Mostrar informações de versão |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ollama init](/pt-pt/mod/ollama/init.md) | Inicializar a configuração no modo interativo |
| [x ollama --cfg](/pt-pt/mod/ollama/--cfg.md) | Gerir a configuração do modelo |
| [x ollama chat](/pt-pt/mod/ollama/chat.md) | Conversar com o modelo |
| [x ollama install](/pt-pt/mod/ollama/install.md) | Instalar ollama |
| [x ollama uninstall](/pt-pt/mod/ollama/uninstall.md) | Desinstalar ollama |
| [x ollama serve](/pt-pt/mod/ollama/serve.md) | Iniciar ollama |
| [x ollama create](/pt-pt/mod/ollama/create.md) | Criar um modelo a partir de um Modelfile |
| [x ollama la](/pt-pt/mod/ollama/la.md) | UI interativa para visualizar e gerir modelos remotos |
| [x ollama show](/pt-pt/mod/ollama/show.md) | Mostrar informações de um modelo |
| [x ollama run](/pt-pt/mod/ollama/run.md) | Executar um modelo |
| [x ollama pull](/pt-pt/mod/ollama/pull.md) | Extrair um modelo de um registo |
| [x ollama push](/pt-pt/mod/ollama/push.md) | Enviar um modelo para um registo |
| [x ollama help](/pt-pt/mod/ollama/help.md) | Ajuda sobre qualquer comando |
| [x ollama ls](/pt-pt/mod/ollama/ls.md) | Ver modelos descarregados localmente |
| [x ollama cp](/pt-pt/mod/ollama/cp.md) | Copiar um modelo |
| [x ollama rm](/pt-pt/mod/ollama/rm.md) | Remover um modelo |
