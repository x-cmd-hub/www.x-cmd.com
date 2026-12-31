---
url: /pt-br/mod/apt/cookbook-1.md
---

# x apt - Gerenciamento de pacotes Debian/Ubuntu mais inteligente

Para quem trabalha frequentemente com Debian, Ubuntu ou suas derivadas (como Kali, Raspberry Pi OS), o comando `apt` certamente é familiar. Mas você já sentiu que o `apt` nativo é meio inconveniente na hora de buscar pacotes, trocar para um mirror mais rápido ou verificar vulnerabilidades de segurança? `x apt` nasceu para resolver esses pontos de atrito! Ele traz todos os recursos do `apt` e ainda adiciona muitos aprimoramentos para deixar seu fluxo de gerenciamento de pacotes mais eficiente e agradável.

<Terminal demo="/cookbook/mod/apt.1.cn.json" size="large" />

## Destaques dos recursos

::::ul
:::li Exploração interativa
Adeus à enxurrada de informação do `apt search`. Use a interface baseada em `fzf` ou `pick` para encontrar, pré-visualizar e selecionar pacotes com facilidade.
:::

:::li Troca de mirror em um clique
Suporte nativo a mirrors chineses (Alibaba, Tsinghua, USTC etc.). `x apt mirror` deixa você trocar sem esforço, sem editar `sources.list` à mão.
:::

:::li Varredura de segurança
`osv-scanner` integrado. `x apt osv` ajuda você a varrer os pacotes instalados em busca de vulnerabilidades conhecidas com um único comando, protegendo a segurança do seu sistema.
:::

:::li Proxy inteligente
`x apt proxy` facilita configurar e gerenciar proxies de rede para as operações do `apt`.
:::

:::li sudo Transparente
Para operações que exigem privilégios de root (instalação, atualizações, troca de mirror), `x apt` usa `sudo` de forma inteligente, sem precisar adicioná-lo manualmente.
:::
::::

## Exploração interativa: navegue pelos softwares como em uma loja de aplicativos

Canso de rolar a lista de resultados do `apt search`? Basta rodar `x apt` (ou `x apt fz`) e experimentar!

```sh
x apt
```

Isso abre uma interface interativa baseada em `fzf` (se o seu ambiente suportar). Com ela você pode:

1.  **Busca em tempo real:** digite palavras-chave para filtrar os pacotes dinamicamente.
2.  **Pré-visualização detalhada:** selecione um pacote e o painel à direita mostra as informações do `apt show`, incluindo descrição, versão e dependências, com destaque de sintaxe para leitura confortável.
3.  **Ações rápidas:** depois de selecionar um pacote, um menu aparece para você escolher o próximo passo: instalar, reinstalar, ver detalhes ou até mesmo abrir a página oficial do pacote no repositório!

![x apt](/pt-br/image/mod/apt.1_1.webp)

Essa abordagem interativa melhora bastante a eficiência de encontrar e decidir qual software instalar.

## Adeus à troca manual de mirror: trocar de mirror é fácil

Em algumas redes, as fontes oficiais do `apt` podem não ser a melhor opção. `x apt mirror` deixa a troca de fonte mais fácil do que nunca.

Primeiro, veja quais mirrors têm suporte:

```sh
x apt mirror ls
```

Você verá uma lista parecida com esta, com os sites de mirror mais usados e seus aliases:

```
Code          Url                                  Name
ali           mirrors.aliyun.com                   Alibaba Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
bfsu          mirrors.bfsu.edu.cn                  BFSU
ustc          mirrors.ustc.edu.cn                  USTC
tencent       mirrors.tencent.com                  Tencent Cloud
```

Quer trocar para o mirror da Tsinghua? Basta executar:

```sh
x apt mirror set tuna
```

O `x apt` faz backup automaticamente da sua configuração de fontes atual e depois modifica de forma inteligente o `/etc/apt/sources.list` ou os arquivos relacionados, de acordo com o seu sistema (Ubuntu/Debian/Kali/Raspberry Pi) e a sua arquitetura, substituindo as fontes oficiais pelas da Tsinghua (as fontes de atualização de segurança costumam permanecer oficiais ou usar mirrors específicos). Por fim, ele executa `apt update` automaticamente para atualizar a lista de pacotes. Todo o processo dispensa editar arquivos à mão e acontece em um único passo! Para restaurar a configuração anterior, use `x apt mirror unset`.

## Varredura de segurança do sistema: evite problemas antes que aconteçam

Existem vulnerabilidades conhecidas nos pacotes instalados no seu sistema? `x apt osv` pode ajudar você a verificar.

```sh
x apt osv
```

Este comando invoca a poderosa ferramenta `osv-scanner` para varrer todos os pacotes instalados via `dpkg` (ou seja, os pacotes gerenciados pelo `apt`) e compara-os com a base de dados OSV (Open Source Vulnerability), listando as vulnerabilidades de segurança encontradas. Isso é essencial para manter a segurança de servidores ou ambientes de desenvolvimento.

::: tip
`x apt` aprimora muito a experiência do `apt` nativo com esses recursos cuidadosamente desenhados. Ele preserva todas as capacidades do `apt` (você ainda pode usar `x apt update`, `x apt upgrade`, `x apt remove <package>` etc.), ao mesmo tempo em que deixa você mais proficiente no gerenciamento de pacotes Debian/Ubuntu graças à interface interativa, ao gerenciamento conveniente de mirror e proxy e aos recursos de varredura de segurança.
:::

Experimente `x apt` agora e sinta o gerenciamento de pacotes pela linha de comando mais inteligente e eficiente!
