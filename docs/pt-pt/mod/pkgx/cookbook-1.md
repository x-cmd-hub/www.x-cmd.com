---
url: /pt-pt/mod/pkgx/cookbook-1.md
---

# x pkgx - Diz adeus às instalações tediosas e executa as tuas ferramentas na hora

Cansado de configurar ambientes de desenvolvimento e instalar dependências? Preocupado com conflitos de versão entre projetos diferentes? O módulo `x pkgx` traz uma experiência totalmente nova! Construído sobre o poderoso `pkgx` ([pkgx.dev](https://pkgx.dev)), ele permite descarregar e executar milhares de ferramentas de código aberto sem nenhuma instalação ou configuração prévia. Imagina iniciar qualquer ferramenta de que tu precises com um único comando — como mágica!

## Exploração interativa: o teu kit de ferramentas portátil

Queres saber quais ferramentas incríveis o `pkgx` suporta? Basta digitar no teu terminal:

```sh
x pkgx
```

::: tip
Isso abre uma interface interativa (equivalente a executar `x pkgx ls`), listando todos os pacotes disponíveis
:::

Isso abre uma interface interativa que lista todos os pacotes disponíveis. Tu podes navegar e procurar com facilidade, assim como quando compra ferramentas numa loja de aplicações. Diz adeus às pesquisas intermináveis na web — o `x pkgx` traz o mundo inteiro das ferramentas de código aberto para a ponta dos teus dedos!

![x pkgx](/pt-pt/image/mod/pkgx.1_1.webp)

![x pkgx](/pt-pt/image/mod/pkgx.1_2.webp)

## Execução instantânea: acesso direto ao comando, sem espera

O mais legal do `pkgx` é a "execução instantânea". Suponha que tu queiras usar o runtime JavaScript `bun` para executar um trecho de código, mas não o instalou. Sem problema! Com o `x pkgx`, tu podes fazer isso:

```sh
x pkgx bun --eval 'console.log("hello world")'
```

::: info
O x pkgx prepara automaticamente o ambiente de runtime do bun a pedido, em segundo plano, e então executa o comando que tu especificaste
:::

Viu? O `x pkgx` prepara automaticamente o ambiente de runtime do `bun` a pedido, em segundo plano, e então executa o teu comando `bun --eval '...'`. Todo o processo não exige download manual, instalação nem configuração de variáveis de ambiente. Usa e segue em frente, sem deixar rastros — mantendo o teu sistema limpo e organizado. Isso é perfeito para testes rápidos, execução de scripts ou uso de versões específicas de ferramentas em projetos diferentes!

## Ambiente dinâmico: carregamento a pedido, adiciona o que precisar

Às vezes tu podes precisar usar temporariamente todos os comandos de uma ferramenta na tua sessão de Shell atual, e não apenas executar um único comando. Por exemplo, tu queres usar livremente a poderosa ferramenta de pesquisa difusa `fzf` no teu terminal atual. O `x pkgx` resolve isso facilmente:

```sh
eval "$(x pkgx +fzf)"
```

Depois de executar esse comando, o `pkgx` adiciona o `fzf` de forma inteligente ao teu ambiente de Shell atual. Agora tu podes digitar comandos `fzf` diretamente e usar todos os teus recursos, como se o tivesse instalado no teu sistema. Quando tu fechas esse Shell ou abres outro, essa melhoria temporária do ambiente desaparece sem fazer mudanças permanentes no teu sistema. Essa abordagem de "carregamento a pedido" é flexível e segura ao mesmo tempo.

::: tip
Usa `eval "$(x pkgx +fzf)"` para adicionar temporariamente ferramentas ao teu ambiente de Shell atual
:::

---

O módulo `x pkgx` abre a porta para um novo mundo de uso conveniente e eficiente de ferramentas. Seja na exploração interativa, na execução instantânea, no melhoramento dinâmico do ambiente ou na integração perfeita com comandos nativos, ele procura simplificar o teu fluxo de trabalho de desenvolvimento e deixar-te focado no que realmente importa — criar! Experimenta o `x pkgx` agora e vivencie o futuro das ferramentas de linha de comandos!
