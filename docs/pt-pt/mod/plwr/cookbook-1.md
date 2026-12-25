---
url: /pt-pt/mod/plwr/cookbook-1.md
---

# Como capturar uma página web

Há pouco precisei partilhar alguns sites interessantes nas redes sociais. Parte deles não reconhece direito links externos. Uma imagem também deixa ver o que importa rápido e serve de anotação. Por isso eu precisava de um jeito simples de exportar uma página web como imagem e partilhar.

Abaixo vão três situações e, em cada uma, um jeito de transformar uma página web em imagem.

## linha de comandos do x-cmd: `x plwr shot`

Essa opção baseia-se no Playwright.

## O jeito mais simples -- uma extensão do navegador

Se tu não precisas processar em lote, uma extensão do navegador é a opção mais simples.

Hoje eu uso o GoFullPage.

Uma extensão também acompanha as preferências do navegador (um proxy, por exemplo). Já o `x plwr shot` não usa a configuração atual do teu navegador.

Antes de usar qualquer extensão, olhe com cuidado as permissões que ela pede.

## Outros conversores online

Os sites abaixo têm anúncios. Cuidado também com a privacidade.

- [freeconvert](https://www.freeconvert.com/webpage-to-jpg): ajustes avançados de parâmetros
- [i2img](https://www.i2img.com/url-to-image): aceita 800px, 1280px e 1440px, e dá para escolher jpeg, png ou webp

Ou pesquisa por conta própria:

- No DuckDuckGo, [procurar webpage to picture](https://duckduckgo.com/?q=webpage+to+picture)
- No Bing, [procurar webpage to picture](https://www.bing.com/search?q=webpage+to+picture)

## Outras soluções que não adotei

Não tê-las adotado não quer dizer que não funcionem ou que sejam ruins. Eu só ainda não experimentei, e não olhei mais a fundo a qualidade dos projetos.

Acho que uma solução assim precisa de renderizar o HTML de verdade, então precisa de um framework de navegador comum e muito usado. Opções antigas ou pouco usadas dão problema nos detalhes.

Por isso não fui de CutyCapt, que se baseia no Qt WebKit.

https://superuser.com/questions/280552/how-can-i-render-a-website-as-an-image-from-the-shell
