---
url: /pt-br/mod/jina.md
---
# x jina

CLI para o jina.ai, fornecendo funções para obter conteúdo de sites web, gerar dados vetoriais, etc.


::: tip
- Obter a chave de API da jina: https://jina.ai/embeddings/#apiform
- No ambiente interativo use `x jina init` para inicializar a configuração. A configuração será salva localmente.
- Execute o comando `x jina --cfg apikey=<apikey>` para adicionar a chave de API.
:::


## Exemplo

Recuperar o conteúdo do site x-cmd, retornado no formato Markdown; forma curta de 'x jina reader https://x-cmd.com'

```sh
x jina https://x-cmd.com
```

Recuperar o conteúdo do site x-cmd, retornado no formato HTML

```sh
x jina reader --html https://x-cmd.com
```

Listar todos os modelos de embedding

```sh
x jina embed model ls
```

Gerar dados vetoriais para a string 'how are you'

```sh
x jina embed generate how are you
```

Gerar dados vetoriais para a string 'license file'

```sh
x jina embed generate --file ./license
```

Gerar dados vetoriais para a string "how are you" por streaming

```sh
echo how are you | x jina embed generate -
```

Dividir o arquivo LICENSE usando o delimitador '\n' e encontrar as três frases com maior semelhança à representação vetorial de 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Descobrir qual arquivo, entre o arquivo a e o arquivo b, tem a maior semelhança com o conteúdo de 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

Listar todos os modelos de reranker

```sh
x jina reranker model ls
```
## Introdução

Baseado na interface da empresa jina.ai, o módulo Jina oferece principalmente as seguintes funcionalidades:


- Leitor de páginas web
- Embedding de texto
- Reordenação de informações



## Principais recursos

Com a funcionalidade de Reader do módulo Jina, damos aos grandes modelos de IA a capacidade de recuperar o conteúdo de páginas web de forma prática e em tempo real.

Seja modelos locais como llmf e ollama, ou modelos na nuvem como ChatGPT, Kimi e Gemini, todos conseguem recuperar o conteúdo de páginas web e processá-lo em tempo real.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x jina init](/pt-br/mod/jina/init.md) | Inicializar a configuração no modo interativo |
| [x jina --cfg](/pt-br/mod/jina/--cfg.md) | Gerenciar itens de configuração como apikey, etc. |
| [x jina embedding](/pt-br/mod/jina/embedding.md) | Representar o significado do texto usando vetores |
| [x jina reranker](/pt-br/mod/jina/reranker.md) | Gerar dados de reranker |
| [x jina reader](/pt-br/mod/jina/reader.md) | Obter dados do site |
| [x jina search](/pt-br/mod/jina/search.md) | Pesquisar a consulta na web e retornar os cinco melhores resultados |
