---
url: /pt-br/mod/pkgx/cookbook-1.md
---

# x pkgx - Diga adeus às instalações tediosas e rode suas ferramentas na hora

Cansado de configurar ambientes de desenvolvimento e instalar dependências? Preocupado com conflitos de versão entre projetos diferentes? O módulo `x pkgx` traz uma experiência totalmente nova! Construído sobre o poderoso `pkgx` ([pkgx.dev](https://pkgx.dev)), ele permite baixar e rodar milhares de ferramentas de código aberto sem nenhuma instalação ou configuração prévia. Imagine iniciar qualquer ferramenta de que você precise com um único comando — como mágica!

## Exploração interativa: seu kit de ferramentas portátil

Quer saber quais ferramentas incríveis o `pkgx` suporta? Basta digitar no seu terminal:

```sh
x pkgx
```

::: tip
Isso abre uma interface interativa (equivalente a rodar `x pkgx ls`), listando todos os pacotes disponíveis
:::

Isso abre uma interface interativa que lista todos os pacotes disponíveis. Você pode navegar e buscar com facilidade, assim como quando compra ferramentas em uma loja de aplicativos. Diga adeus às buscas intermináveis na web — o `x pkgx` traz o mundo inteiro das ferramentas de código aberto para a ponta dos seus dedos!

![x pkgx](/pt-br/image/mod/pkgx.1_1.webp)

![x pkgx](/pt-br/image/mod/pkgx.1_2.webp)

## Execução instantânea: acesso direto ao comando, sem espera

O mais legal do `pkgx` é a "execução instantânea". Suponha que você queira usar o runtime JavaScript `bun` para executar um trecho de código, mas não o instalou. Sem problema! Com o `x pkgx`, você pode fazer isso:

```sh
x pkgx bun --eval 'console.log("hello world")'
```

::: info
O x pkgx prepara automaticamente o ambiente de runtime do bun sob demanda, em segundo plano, e então executa o comando que você especificou
:::

Viu? O `x pkgx` prepara automaticamente o ambiente de runtime do `bun` sob demanda, em segundo plano, e então executa o seu comando `bun --eval '...'`. Todo o processo não exige download manual, instalação nem configuração de variáveis de ambiente. Use e siga em frente, sem deixar rastros — mantendo seu sistema limpo e organizado. Isso é perfeito para testes rápidos, execução de scripts ou uso de versões específicas de ferramentas em projetos diferentes!

## Ambiente dinâmico: carregamento sob demanda, adicione o que precisar

Às vezes você pode precisar usar temporariamente todos os comandos de uma ferramenta na sua sessão de Shell atual, e não apenas rodar um único comando. Por exemplo, você quer usar livremente a poderosa ferramenta de busca difusa `fzf` no seu terminal atual. O `x pkgx` resolve isso facilmente:

```sh
eval "$(x pkgx +fzf)"
```

Depois de executar esse comando, o `pkgx` adiciona o `fzf` de forma inteligente ao seu ambiente de Shell atual. Agora você pode digitar comandos `fzf` diretamente e usar todos os seus recursos, como se o tivesse instalado no seu sistema. Quando você fecha esse Shell ou abre outro, essa melhoria temporária do ambiente desaparece sem fazer mudanças permanentes no seu sistema. Essa abordagem de "carregamento sob demanda" é flexível e segura ao mesmo tempo.

::: tip
Use `eval "$(x pkgx +fzf)"` para adicionar temporariamente ferramentas ao seu ambiente de Shell atual
:::

---

O módulo `x pkgx` abre a porta para um novo mundo de uso conveniente e eficiente de ferramentas. Seja na exploração interativa, na execução instantânea, no aprimoramento dinâmico do ambiente ou na integração perfeita com comandos nativos, ele busca simplificar seu fluxo de trabalho de desenvolvimento e deixar você focado no que realmente importa — criar! Experimente o `x pkgx` agora e vivencie o futuro das ferramentas de linha de comando!
