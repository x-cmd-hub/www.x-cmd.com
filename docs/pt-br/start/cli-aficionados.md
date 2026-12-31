---
url: /pt-br/start/cli-aficionados.md
---

# Sobre o x-cmd

O `x-cmd` (pronunciado "x command") é um **conjunto de ferramentas e biblioteca de linha de comando** escrito em `POSIX shell`, projetado para ajudar os usuários a concluir tarefas de forma mais eficiente e confortável na linha de comando.

O `x-cmd` organiza o código internamente como [mod (módulos)](/pt-br/mod/.md) e invoca externamente diferentes módulos funcionais por meio de comandos `x <mod>`, como [`x ip`](/pt-br/mod/ip.md) para chamar as funcionalidades relacionadas a informações de IP.

## Módulos principais

::::ul
:::li Otimizando ferramentas de comando tradicionais
Encapsula ferramentas de comando tradicionais para torná-las mais usáveis e oferecer saídas mais legíveis, como [`x ping`](/pt-br/mod/ping.md), [`x cd`](/pt-br/mod/cd.md), [`x apt`](/pt-br/mod/apt.md), [`x git`](/pt-br/mod/git.md)
:::

:::li Gerenciador de pacotes
Um [gerenciador de pacotes](/pt-br/pkg/get-started.md) que funciona sem privilégios de `root`, implementado em `POSIX shell` e `awk`, que obtém e usa ferramentas open source de terceiros (como [`node`](/pt-br/pkg/node.md), [`fzf`](/pt-br/pkg/fzf.md), [`nvim`](/pt-br/pkg/nvim.md)) de um jeito leve e seguro
:::

:::li CLI leve para scripts
Integra funções comuns de linha de comando, oferecidas de forma mais leve e eficiente, como [`x theme`](/pt-br/mod/theme.md), [`x tldr`](/pt-br/mod/tldr.md), [`x ws`](/pt-br/mod/ws.md), [`x openai`](/pt-br/mod/openai.md)
:::
::::

## Como conjunto de ferramentas de linha de comando

Em cenários interativos de linha de comando, o `x-cmd` é o "Manopla do Infinito" do "universo de linha de comando", com módulos como Joias do Infinito individuais:

::::ul
:::li x theme
Embelezar a linha de comando, oferecendo mais de 130 temas de prompt, o recurso `symbol`, o recurso `emoji` e a funcionalidade `transient`

![x theme](/pt-br/image/start/other-theme.webp)
:::

:::li x advise
Completa comandos parciais, use a tecla `Tab` para obter os itens de completion de comandos e as sugestões correspondentes

![x advise](/pt-br/image/start/other-advise.en.webp)
:::

:::li x install / x pkg
Baixa e instala ferramentas de software de terceiros, oferecendo métodos de instalação para 1000 ferramentas de software

![x install](/pt-br/image/start/other-install.en.webp)
:::

:::li Módulos de IA
`x openai` e outros módulos têm acesso a `openai` e a outros `LLMs`, como usar serviços do `ChatGPT` na linha de comando

![@gpt](/pt-br/image/start/other-gpt.en.webp)
:::
::::

## Como biblioteca de ferramentas de shell

O `x-cmd` pode ser usado como biblioteca de ferramentas de `POSIX shell`, oferecendo funcionalidades importantes que faltam à scripting moderna:

- Use os módulos `x jq` e `x yq` para baixar automaticamente o `jq` e o `yq`, processando dados json/yml obtidos de APIs da Web com o mínimo de impacto no ambiente
- Use os componentes de Terminal UI interativos fornecidos pelo módulo `x ui` para aprimorar a experiência de interação dos scripts com o mínimo de dependências

::: warning Não recomendado como biblioteca antes da v1
- **O foco atual do desenvolvimento são os módulos de aplicação**. O plano é acumular rapidamente a experiência prática dos módulos de aplicação, esclarecer os requisitos e o equilíbrio dos elementos de design e continuar lapidando a interface e o design do `x-cmd` como biblioteca
- **Não há garantia de compatibilidade futura antes da v1**. Embora tentemos manter a compatibilidade futura dos módulos já documentados como públicos, no fim, pela simplicidade e pela experiência do usuário na v1, as interfaces de biblioteca serão continuamente enxugadas e ajustadas
- Ainda estamos explorando as melhores formas de chamar funções de biblioteca nos vários `POSIX shell`, fazendo ajustes equilibrados com base em desempenho, desempenho do hardware mais comum, cenários de uso e outros fatores
:::

## x-cmd e os comandos nativos

Para ferramentas de comando tradicionais e comandos nativos (como o `ping`), os módulos correspondentes do `x-cmd` não são substitutos, mas **aprimoramentos**, como o Homem de Ferro e o Tony:

- Os módulos do `x-cmd` focam em melhorar a experiência de uso dos recursos mais usados dos comandos nativos (cerca de 20%), sem encapsular (e sem precisar encapsular) toda a funcionalidade dos comandos nativos
- Os comandos nativos instalados no sistema priorizam a **estabilidade**; os módulos do `x-cmd` focam mais em oferecer **interação conveniente e experiência de usuário**
- Para os recursos em que os comandos nativos não são convenientes de integrar, o `x-cmd` pode aproveitar as vantagens do script `shell` para baixar ferramentas de software de terceiros sob demanda e estender suas funcionalidades

Pegando o módulo `x docker` como exemplo:
- O comando `x docker` consegue executar todos os subcomandos do `docker`; os aprimoramentos do módulo focam principalmente em imagens, contêineres, redes, logs e outras funções comuns
- O `x docker` oferece aprimoramentos de visualização mais ricos, como o `x docker ps` ver e gerenciar contêineres do `docker` por meio de um APP interativo na linha de comando
- Os comandos comuns têm aliases mais curtos; por exemplo, `x docker` pode ser abreviado como `xd`, e `x docker image` como `xd img`

## Segurança e privacidade

::::ul
:::li Transparência do código
Implementado em `shell` e `awk`, cada linha de código pode ser revisada e verificada
:::

:::li Fontes de pacotes confiáveis
Os pacotes do sistema pkg são confirmados pelo time do `x-cmd` a partir de fontes oficiais e reempacotados para reduzir potenciais problemas de segurança
:::

:::li Prioridade ao sandbox de contêineres
Prioriza isolar aplicações e serviços em ambientes de sandbox, para reduzir riscos e aumentar a segurança
:::

:::li Controle de permissões seguro
Prioriza tecnologias com mecanismos de controle de permissões embutidos, como `Deno` e `WASM`, para garantir a segurança do ambiente de execução
:::

:::li Compartilhamento de dados minimizado
Os serviços projetados usam e compartilham apenas as informações estritamente necessárias ao coletar, transmitir e processar dados. Por exemplo, ao usar serviços de consulta de endereço MAC, apenas os dez primeiros dígitos do MAC do dispositivo são enviados
:::
::::

## Por fim

O time do `x-cmd`, guiado pela filosofia `Unix`, busca fazer do `x-cmd` um conjunto de ferramentas seguro, transparente, poderoso e interessante.

O `x-cmd` começou com `bash`, ganhou forma com `shawk` e se mistura aos ecossistemas modernos de scripting, às ferramentas binárias open source, aos serviços em nuvem e à IA/LLM. Baseado em ambientes `Unix/POSIX`, o `x-cmd` acabará se tornando a Manopla do Infinito para quem desenvolve software livre e open source, reunindo a sabedoria coletiva na palma da mão, removendo obstáculos para a imaginação e a criatividade e abrindo possibilidades infinitas.

- Instalação rápida: `eval "$(curl https://get.x-cmd.com)"`
- Guia de instalação mais detalhado: [start/install](/pt-br/start/.md)
- Aguardando o seu star no `Github` ou a recomendação do `x-cmd` a amigos
