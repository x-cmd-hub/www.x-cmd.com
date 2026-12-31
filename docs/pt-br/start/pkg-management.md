---
url: /pt-br/start/pkg-management.md
---

# Introdução ao PKG do X-CMD e comparação

Além de aproveitar por completo as poderosas capacidades do POSIX Shell, do AWK e de uma série de ferramentas Unix já pré-instaladas, os módulos do X-CMD usam numerosas ferramentas externas poderosas (como jq, yq, jj, fzf etc.).

Queremos resolver diretamente o download e a instalação dessas dependências de ferramentas externas de um jeito seguro e com o mínimo de impacto no ambiente; em vez de deixar essas instalações de dependências por conta dos usuários — e com certeza sem querer incomodar usuários root.

Durante os três últimos anos de desenvolvimento, pesquisamos múltiplas soluções do mercado. As comparações a seguir não pretendem concluir superioridade ou inferioridade, e sim apenas apresentar a filosofia de design do pkg e os cenários aplicáveis.

## Características e filosofia de design do [`x pkg`](/pt-br/pkg/.md)

<!-- > [Introdução aos metadados do pkg](/pt-br/pkg/meta.md) · [Fontes de software do pkg](/pt-br/pkg/source.md) · [Detalhes de implementação do pkg](/pt-br/pkg/impl.md) -->

::::ul
:::li Suporte multiplataforma
Disponível no Windows, Linux e MacOS (suporte a sistemas semelhantes ao BSD será adicionado depois)
:::

:::li Contagem e versões enxutas no pkg
Economiza o esforço de implementar mais monitoramento da cadeia de suprimentos:

- Minimizar a contagem cobrindo os cenários principais de desenvolvimento e operação de sistemas
- Minimizar as versões de softwares cobrindo as versões principais ativamente mantidas
- Softwares e versões não cobertos pelo pkg são atendidos pela introdução de outros ecossistemas
:::

:::li Reduzir a sobrecarga
Menor sobrecarga de tamanho de download, tempo de carregamento e tempo de partida
:::

:::li Minimizar mudanças no ambiente
Minimizar as mudanças no ambiente; se elas forem inevitáveis, declará-las explicitamente para evitar surpresas que possam causar bugs (sem surpresas).
:::
::::

## [`x pkg`](/pt-br/pkg/.md) vs gerenciadores de pacotes do sistema

Gerenciadores de pacotes do sistema são o apt, dnf/yum, pacman etc., fornecidos pelos vendors das distribuições.

::::ul
:::li Vantagens do gerenciamento de pacotes do sistema
1. Relativamente estáveis e confiáveis, com a maior integração com o sistema operacional
2. O x-cmd já aprimorou o uso diário na forma de módulos: [apt](/pt-br/mod/apt.md)/[yum](/pt-br/mod/yum.md)/[dnf](/pt-br/mod/dnf.md)/[pacman](/pt-br/mod/pacman.md)
:::
::::

### Limitações do gerenciamento de pacotes do sistema

::::ul
:::li Exige privilégios root
- Em cenários de operação de nível de produção, os privilégios root às vezes não estão disponíveis, ou o uso deles é desaconselhado
- Atualizar o software A pode acabar atualizando uma série de dependências de sistema B, C, D, e essas atualizações de dependência podem fazer o software existente se comportar mal, aumentando as variáveis que perturbam a estabilidade do sistema
- Em cenários de operação, já foram observados problemas de software causados por atualizações de dependências do sistema, infelizmente ocorridos durante entregas ou demonstrações para clientes
- Não vale arriscar mudanças nas dependências do sistema por causa de um jq, fzf ou traceroute
- Risco alto leva a baixa eficiência de trabalho
:::

:::li Versões de sistema antigas
Pegando o fzf como exemplo, a versão mais recente em 9 de outubro de 2024 é <u>0.55.0</u>:

| Sistema | Versão do fzf |
|--------|-------------|
| ubuntu 22.04 (LTS, com suporte até 2027) | 0.29.0 |
| ubuntu 24.04 | 0.44.1 |

- As atualizações de softwares diferentes em distribuições posicionadas de forma diferente são resultado de escolhas de posicionamento de cenário e de custo de lançamento/revisão
- Cenários de uso diferentes exigem métodos de instalação mais adequados; acomodar essa diversidade traz custos de uso, e o [x install](/pt-br/install/.md) existe para reduzir esse custo
- Versões de software muito antigas reduzem a eficiência do trabalho e fazem os usuários encontrarem bugs já conhecidos
- A inconsistência gera muitos bugs e problemas de uso possíveis: parâmetros não suportados em ferramentas intermediárias de scripts, erros de parâmetro desconhecido encontrados pelos usuários, falhas difíceis de reproduzir causadas por parâmetros que saíram de vigor
:::
::::

### Resumo

Os detalhes dessas ferramentas não são onde você quer gastar tempo no trabalho. O x-cmd pkg, simplesmente ocupando espaço no diretório HOME, pode:

- Manter as versões das ferramentas consistentes em um dado momento
- Usar recursos de versões mais recentes em condições seguras
- Minimizar o encontro com bugs já conhecidos em versões antigas

## [`x pkg`](/pt-br/pkg/.md) vs nix | brew

1. Não disponível no Windows
2. Embora o root não seja necessário para o uso, a instalação exige root
3. O pessoal de operações não tem privilégios root, ou é obrigado a minimizar o uso de root para reduzir o impacto nas dependências do sistema; portanto, naturalmente não consegue instalar nix e brew nos ambientes de operação
4. A sobrecarga da instalação é bem grande, inadequado para uso em contêineres pequenos

## [`x pkg`](/pt-br/pkg/.md) vs [pixi](/pt-br/mod/pixi.md) | [asdf](/pt-br/mod/asdf.md) | [pkgx](/pt-br/mod/pkgx.md)

| característica | pixi | [`x pkg`](/pt-br/pkg/.md) | asdf |
| --- | --- | --- | --- |
| Linguagem de desenvolvimento | rust | posix shell | bash |
| Tamanho compactado da release e dependências | 10MB | menos de 1.5MB | 3.3MB |
| Total de softwares | 30000+ | 600+ | 800+ |
| contêiner alpine | Muitas ferramentas comuns não rodam | Exceto por poucas (jíshǎoshù) ferramentas, todas rodam | Não roda, exige a instalação do bash e do git |
| Manutenção do ecossistema | conda, comercial e da comunidade | time do x-cmd | comunidade |

### Observações sobre a comparação

::::ul
:::li Indicador Alpine
- Usuários intensive de contêineres alpine, portanto a aplicabilidade dentro de contêineres alpine é um indicador central de design
- Teoricamente, usuários de contêiner não deveriam entrar direto no contêiner para fazer operações; mas em cenários reais de teste e desenvolvimento, essa necessidade é difícil de evitar
:::

:::li Pixi
- O Pixi é baseado no ecossistema conda: grande quantidade, alta qualidade
- Desenvolvido com Rust: excelente em tamanho, eficiência de partida e experiência do usuário
- O maior problema atual do Pixi é que muitas ferramentas comuns não podem ser usadas no Alpine (como o jq)
- O ecossistema conda não está disponível no OpenBSD, FreeBSD e NetBSD, que sempre foi o objetivo do x-cmd pkg
- O x-cmd vê hoje o pixi como complementar ao pkg: alguns módulos do x-cmd usam ferramentas do pixi, como [btop](/pt-br/mod/btop.md) e [htop](/pt-br/mod/htop.md); esses pacotes e ferramentas não são introduzidos no x-cmd pkg
:::

:::li pkgx
- Ótima ferramenta, iniciada pelo desenvolvedor do Brew, desenvolvida com Typescript
- Cerca de 1500+ pacotes no total
- Maior problema: não pode ser usada no Windows nem no Alpine
- Oferece o módulo pkgx para ajudar os usuários interessados a instalar e ativar rapidamente, com TUI incluída
:::
::::

### Complementaridade com os ecossistemas acima e diretrizes de desenvolvimento

Os softwares desta seção são os mais próximos dos cenários-alvo e da filosofia de design do x-cmd pkg. Diretrizes de desenvolvimento futuro:

1. Controlar o escopo de gerenciamento do pkg; softwares perfeitamente cobertos pelo pixi/conda e pelo pkgx não serão introduzidos pelo pkg, sob a premissa do ponto 2 abaixo
2. Reduzir o custo de escolha do usuário:
   - Reforçar o [x install](/pt-br/install/.md), unificar os nomes de ferramentas/pacotes, ter todos os métodos de instalação à vista
   - Por meio do empacotamento em módulos, avaliar de forma abrangente e usar os melhores, mais rápidos e mais seguros métodos de uso
   - A não ser que existam fatores significativos como impacto no ambiente do sistema ou segurança, tentar não deixar o usuário se indeciso (jiūjié) sobre se o pacote xx é melhor usar pkg, pixi ou pkgx

### asdf

**Com o asdf como exemplo lustroso, por que desenvolver o x-cmd pkg**

::::ul
:::li Dependência do Bash
O asdf é desenvolvido em bash e exige bash no ambiente
:::

:::li Dependência do Git
A instalação do asdf depende do git:

- O asdf é orientado a cenários de desenvolvimento, então depender do git é uma decisão tecnicamente razoável
- O x-cmd pressupõe cenários de operação:
  - O git raramente vem pré-instalado em máquinas de operação — o ambiente mínimo pressuposto é a imagem Alpine
  - Em 2022, não foi encontrada nenhuma solução portátil de git nem alternativa madura — até surgirem os projetos jj e pixi; hoje o [módulo asdf](/pt-br/mod/asdf.md) resolve o problema da dependência do git com base nisso
  - Para instalar uma ferramenta de software de talvez menos de <u>1MB</u> baixando e instalando <u>40MB+</u> de git, essa sobrecarga é bem grande
:::

:::li Problemas de rede
Os metadados do asdf são gerenciados pelo git, e muitos endereços de download de pacotes de software ficam fora da China; por isso, é difícil acelerar a rede para a região da China.
:::
::::

**O x-cmd oferece o [módulo asdf](/pt-br/mod/asdf.md)** para aprimorar a experiência de uso do asdf

1. Oferece TUI para os usuários navegarem e instalarem pacotes/ferramentas interativamente
2. Quando o ambiente local não tem git, o x-cmd usa o pkg para baixar o jj e substituir a dependência do git do asdf:
   - Não instala o jj para reduzir o impacto no ambiente
   - Se você precisar usar o jj direto no ambiente atual, pode usar `x env try jj`; se precisar instalar no espaço do usuário atual, pode usar `x env use jj`
3. Depois que o módulo asdf é ativado, o x-cmd carrega automaticamente a configuração do asdf, e os usuários não precisam mais gerenciar o código de partida do asdf nos arquivos de configuração do shell

**Valor único do asdf**

A implementação interna do asdf usa nvm/rbenv/pyenv, então consegue reconhecer os arquivos de configuração deles:

- As ferramentas acima acumularam um grande número de usuários desenvolvedores
- A ferramenta env do x-cmd não é compatível (jiānróng) com esses arquivos de configuração; o asdf será uma ferramenta completa, sem preocupações e eficaz
- Atualmente, o x-cmd não usa os pacotes e ferramentas do asdf, exceto no módulo asdf

:::details Outros métodos de uso {open}
1. Use direto `x install asdf` para instalar o asdf
2. Se o ambiente não tiver o git de que o asdf depende, o x-cmd instala o git pelo seu próprio sistema de gerenciamento de pacotes sem afetar o ambiente global
3. Módulo asdf projetado: use direto `x asdf`; se o módulo asdf não estiver disponível localmente, ele dispara automaticamente a instalação oficial do asdf
:::

## Outras direções interessantes

::::ul
:::li wasm
- Acompanhando de perto o avanço do wasm
- O x-cmd adicionou [wasmer](/pt-br/pkg/wasmer.md), [wasmedge](/pt-br/pkg/wasmedge.md) e [wasmtime](/pt-br/pkg/wasmtime.md)
- O tamanho atual do runtime wasm não é pequeno, e a partida e o runtime ainda são apenas razoáveis (chāqiángrényì)
- O modelo de segurança unificado multiplataforma é o destaque mais importante do wasm — esperamos isso
:::

:::li cosmo
O [cosmo](/pt-br/mod/cosmo.md) é desenvolvido pela engenheira lendária [Justine Tunney](https://justine.lol), um projeto incrível e muito completo que vem crescendo nos últimos anos.

Módulo recém-adicionado de mesmo nome (tóngmíng):
- Integra algumas funções para resolver problemas comuns no uso do sistema cosmo
- Download automático, com soluções para instalação global e de sistema dos aplicativos cosmo
- Oferece aplicativo TUI interativo e completion de comandos

O ecossistema atual do [cosmo](/pt-br/mod/cosmo.md) oferece mais de 100 softwares de ferramentas comuns.
:::

:::li Contêineres e tecnologias de isolamento
Contêineres (docker, podman, bwrap) e chroot/proot:
- Essas ferramentas e tecnologias são excelentes, mas só podem ser usadas no Linux
- Acompanhando continuamente o contêiner sem root
- O x-cmd já demonstrou o poder dessas ferramentas em módulos
:::
::::

## Use o módulo [x install](/pt-br/install/.md) para escolher todos os métodos de instalação acima

1. Inicialmente, para reunir todos os scripts de instalação oficiais no formato `curl | sh`, evitando buscas frequentes pelo site oficial do software correspondente para copiar e colar
2. Depois, planejado unificar os nomes de todos os softwares comuns que essas ferramentas conseguem instalar (nem todos), e então integrá-los ao módulo install
3. Use direto `x install <software-name>` para instalar o software
4. Durante a instalação, lista os métodos de instalação adequados para o sistema atual, e o usuário escolhe o método apropriado
5. O volume de trabalho é substancial e está sendo organizado aos poucos

## Leitura complementar

- Visão interativa online de todos os pkgs atualmente coletados: [lista interativa do pkg](/pt-br/pkg/.md)
- [install](/pt-br/install/.md) para o catálogo unificado de softwares e os dados correspondentes
- [Enviar um novo pkg](/pt-br/pkg/submit.md)

## Perguntas frequentes

:::details Os objetivos centrais do x-cmd {open}
Muitos amigos conhecem o x-cmd porque ele baixa centenas de ferramentas de software, mas essa não é a essência nem o objetivo central do x-cmd.

1. Oferecer uma biblioteca posix-shell pequena e robusta, utilizável na maioria dos ambientes posix-shell atuais
2. Com base no item 1, desenvolver alguns encapsulamentos leves de comandos tradicionais para aprimorar a experiência do usuário
3. Permitir que os usuários implantem com um clique seus scripts em python/js ou os de seus colegas, resolvendo automaticamente os problemas de download e de dependências

Nos itens 2 e 3, encontramos respectivamente problemas de binários faltando que precisavam de instalação. As soluções na início do projeto, dois anos atrás:

1. Se as ferramentas puderem ser resolvidas com scripts de shell e awk, tentar escrever módulos para substituí-las
2. No início, oferecemos binários compilados estaticamente, com o plano de selecionar com cuidado 50 binários poderosos e representativos, especialmente desenhando um módulo de build estático para isso
3. Conforme a contagem cresceu e o build estático não deu conta de mais necessidades, foi preciso tentar desenvolver o módulo pkg dois anos atrás
:::

:::details Gerenciamento de pacotes no Windows — scoop, winget, choco {open}
- Só podem ser usados no Windows
- O x-cmd encapsulou os módulos correspondentes, com completion e interface TUI
:::

:::details Resumo {open}
1. O objetivo do x-cmd pkg é oferecer revisão oficial de segurança e de origem, e oferecer a instalação de softwares binários de forma transparente (github, npm)
   - O x-cmd originalmente não queria fazer gerenciamento de pacotes, mas, como precisa instalar ferramentas em ambiente mínimo com o mínimo de intrusão (depende apenas de um ambiente mínimo de comandos posix básicos), o pkg foi desenhado com esse objetivo
   - O x-cmd/pkg nunca pensou em substituir nenhuma ferramenta de gerenciamento de pacotes de terceiros, e menos ainda as de sistema
   - O x-cmd pkg tem 500 softwares e, embora ainda planeje aumentar esse número, não pretende virar uma ferramenta de gerenciamento de pacotes completa — oferece apenas pacotes que atendem (fúhé) aos cenários e necessidades dos usuários do x-cmd
   - Agora o pkg tem outro objetivo: fornecer mais força de ação (xíngdònglì) a partir de softwares open source para o módulo LLM do x-cmd
2. A essência técnica do x-cmd é um conjunto de bibliotecas de shell, então ele usa a forma `x <mod>` para encapsular e aprimorar as ferramentas de gerenciamento de pacotes existentes, como adicionar a visualização e a interação de informações de pacotes locais e remotas, usar inteligência de segurança open source (osv, kve, shodan) e ferramentas (osv-scanner, grype) para prevenção de vulnerabilidades, configurando proxy e trocando espelhos rapidamente:
   - Gerenciamento de pacotes do sistema: [apt](/pt-br/mod/apt.md), [yum](/pt-br/mod/yum.md), [dnf](/pt-br/mod/dnf.md), [pacman](/pt-br/mod/pacman.md) ...
   - Gerenciamento de ferramentas de desenvolvimento: [asdf](/pt-br/mod/asdf.md)
   - Gerenciamento de pacotes de terceiros: [brew](/pt-br/mod/brew.md), [scoop](/pt-br/mod/scoop.md)
   - Sistema wasm: [wasmer](/pt-br/pkg/wasmer.md), [wasmedge](/pt-br/pkg/wasmedge.md), [wasmtime](/pt-br/pkg/wasmtime.md) etc.
   - Sistema [cosmo](/pt-br/mod/cosmo.md)
3. [install](/pt-br/install/.md):
   - Inicialmente, para reunir todos os scripts de instalação oficiais no formato `curl | sh`
   - Agora planeja unificar os nomes de todos os softwares comuns que essas ferramentas conseguem instalar e integrá-los ao módulo install
:::
