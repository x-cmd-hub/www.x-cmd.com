---
url: /pt-pt/mod/apt/cookbook-1.md
---

# x apt - Gestão de pacotes Debian/Ubuntu mais inteligente

Para quem trabalha frequentemente com Debian, Ubuntu ou as tuas derivadas (como Kali, Raspberry Pi OS), o comando `apt` certamente é familiar. Mas tu já sentiste que o `apt` nativo é meio inconveniente na hora de procurar pacotes, trocar para um mirror mais rápido ou verificar vulnerabilidades de segurança? `x apt` nasceu para resolver esses pontos de atrito! Ele traz todos os recursos do `apt` e ainda adiciona muitos aprimoramentos para deixar o teu fluxo de gestão de pacotes mais eficiente e agradável.

<Terminal demo="/cookbook/mod/apt.1.cn.json" size="large" />

## Destaques dos recursos

::::ul
:::li Exploração interativa
Adeus à enxurrada de informação do `apt search`. Usa a interface baseada em `fzf` ou `pick` para encontrar, pré-visualizar e selecionar pacotes com facilidade.
:::

:::li Troca de mirror num clique
Suporte nativo a mirrors chineses (Alibaba, Tsinghua, USTC etc.). `x apt mirror` deixa-te trocar sem esforço, sem editar `sources.list` à mão.
:::

:::li Varredura de segurança
`osv-scanner` integrado. `x apt osv` ajuda-te a varrer os pacotes instalados à procura de vulnerabilidades conhecidas com um único comando, protegendo a segurança do teu sistema.
:::

:::li Proxy inteligente
`x apt proxy` facilita configurar e gerir proxies de rede para as operações do `apt`.
:::

:::li sudo Transparente
Para operações que exigem privilégios de root (instalação, atualizações, troca de mirror), `x apt` usa `sudo` de forma inteligente, sem precisar adicioná-lo manualmente.
:::
::::

## Exploração interativa: navega pelos softwares como numa loja de aplicações

Canso de rolar a lista de resultados do `apt search`? Basta executar `x apt` (ou `x apt fz`) e experimentar!

```sh
x apt
```

Isso abre uma interface interativa baseada em `fzf` (se o teu ambiente suportar). Com ela tu podes:

1.  **Pesquisa em tempo real:** digita palavras-chave para filtrar os pacotes dinamicamente.
2.  **Pré-visualização detalhada:** seleciona um pacote e o painel à direita mostra as informações do `apt show`, incluindo descrição, versão e dependências, com realce de sintaxe para leitura confortável.
3.  **Ações rápidas:** depois de selecionar um pacote, um menu aparece para escolheres o próximo passo: instalar, reinstalar, ver detalhes ou até mesmo abrir a página oficial do pacote no repositório!

![x apt](/pt-pt/image/mod/apt.1_1.webp)

Essa abordagem interativa melhora bastante a eficiência de encontrar e decidir qual software instalar.

## Adeus à troca manual de mirror: trocar de mirror é fácil

Em algumas redes, as fontes oficiais do `apt` podem não ser a melhor opção. `x apt mirror` deixa a troca de fonte mais fácil do que nunca.

Primeiro, vê quais mirrors têm suporte:

```sh
x apt mirror ls
```

Tu verás uma lista parecida com esta, com os sites de mirror mais usados e os teus aliases:

```
Code          Url                                  Name
ali           mirrors.aliyun.com                   Alibaba Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
bfsu          mirrors.bfsu.edu.cn                  BFSU
ustc          mirrors.ustc.edu.cn                  USTC
tencent       mirrors.tencent.com                  Tencent Cloud
```

Queres trocar para o mirror da Tsinghua? Basta executar:

```sh
x apt mirror set tuna
```

O `x apt` faz backup automaticamente da tua configuração de fontes atual e depois modifica de forma inteligente o `/etc/apt/sources.list` ou os ficheiros relacionados, de acordo com o teu sistema (Ubuntu/Debian/Kali/Raspberry Pi) e a tua arquitetura, substituindo as fontes oficiais pelas da Tsinghua (as fontes de atualização de segurança costumam permanecer oficiais ou usar mirrors específicos). Por fim, ele executa `apt update` automaticamente para atualizar a lista de pacotes. Todo o processo dispensa editar ficheiros à mão e acontece num único passo! Para restaurar a configuração anterior, usa `x apt mirror unset`.

## Varredura de segurança do sistema: evita problemas antes que aconteçam

Existem vulnerabilidades conhecidas nos pacotes instalados no teu sistema? `x apt osv` pode ajudar-te a verificar.

```sh
x apt osv
```

Este comando invoca a poderosa ferramenta `osv-scanner` para varrer todos os pacotes instalados via `dpkg` (ou seja, os pacotes geridos pelo `apt`) e compara-os com a base de dados OSV (Open Source Vulnerability), listando as vulnerabilidades de segurança encontradas. Isso é essencial para manter a segurança de servidores ou ambientes de desenvolvimento.

::: tip
`x apt` aprimora muito a experiência do `apt` nativo com esses recursos cuidadosamente desenhados. Ele preserva todas as capacidades do `apt` (tu ainda podes usar `x apt update`, `x apt upgrade`, `x apt remove <package>` etc.), ao mesmo tempo em que te deixa mais proficiente na gestão de pacotes Debian/Ubuntu graças à interface interativa, à gestão conveniente de mirror e proxy e aos recursos de varredura de segurança.
:::

Experimenta `x apt` agora e sinta a gestão de pacotes pela linha de comandos mais inteligente e eficiente!
