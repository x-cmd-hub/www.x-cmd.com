---
url: /pt-br/start/design.md
---

# Visão geral do design do X-CMD

O X-CMD é um conjunto modular de ferramentas de linha de comando desenvolvido com **POSIX Shell** e **AWK**, otimizado para as exigências da era da nuvem.
Ele inclui um [gerenciador de pacotes](/pt-br/pkg/.md) que não exige privilégios de root, o que permite baixar sob demanda e integrar ferramentas binárias open source para estender a funcionalidade e melhorar o desempenho.

O objetivo de design do X-CMD: **aprimorar as capacidades da linha de comando em vez de substituir por completo as ferramentas existentes**, alcançando extensibilidade por meio de uma modularidade flexível.


## Aprimoramentos de funcionalidade


::::ul
:::li Aprimoramento de comandos tradicionais
Extensões encapsuladas para comandos POSIX comuns:
- [`x uname`](/pt-br/mod/uname.md) - saída embelezada para melhorar a legibilidade
- [`x cd`](/pt-br/mod/cd.md) - [módulo cd](/pt-br/mod/cd.md), troca de diretório aprimorada com suporte a salto rápido
:::
:::li Download de ferramentas sob demanda
O gerenciador de pacotes integrado cobre os cenários mais comuns:
- [`x jq`](/pt-br/mod/jq.md) - oferece processamento interativo de JSON combinado com o [fzf](/pt-br/pkg/fzf.md)
:::
:::li Acesso a serviços em nuvem e IA
Acesso a serviços em nuvem implementado por meio do encapsulamento de `curl`:
- [`x gh`](/pt-br/mod/gh.md) - [módulo gh](/pt-br/mod/gh.md), gestão do GitHub com uma interface amigável
- [`x gl`](/pt-br/mod/gl.md), [`x gt`](/pt-br/mod/gt.md), [`x cb`](/pt-br/mod/cb.md) - [módulo gl](/pt-br/mod/gl.md), [módulo gt](/pt-br/mod/gt.md), [módulo cb](/pt-br/mod/cb.md) para GitLab, Gitee e Codeberg
- [`x tldr`](/pt-br/mod/tldr.md) - [módulo tldr](/pt-br/mod/tldr.md), consulta rápida de exemplos de comandos
- [`x openai`](/pt-br/mod/openai.md), [`x gemini`](/pt-br/mod/gemini.md) - [módulo openai](/pt-br/mod/openai.md), [módulo gemini](/pt-br/mod/gemini.md) para acesso a LLM
:::
::::


## Estudo de caso: o módulo tping

O [módulo tping](/pt-br/mod/tping.md) é um exemplo típico da filosofia de design do X-CMD.

### Estrutura do módulo
O `tping` é composto por três partes:
1. **Coleta de dados (run)**: usa `curl` para obter os dados de conexão Telnet, trata erros e oferece downloads alternativos.
2. **Parsing dos dados (parse)**: usa AWK para processar os dados, unificar formatos e garantir compatibilidade entre plataformas.
3. **Visualização dos dados (vis)**: suporta CSV, TSV, JSON, mapas de calor, gráficos de barras e outros formatos para a análise do usuário.

Implementação completa: [código-fonte do tping](https://github.com/x-cmd/x-cmd/tree/main/mod/tping).

### O POSIX SHELL é ineficiente? Por que usar shell/awk? Por que não desenvolver com Rust/Go?

Muita gente questiona a eficiência de shell/awk, mas para ferramentas como o `tping`, os gargalos de desempenho estão sobretudo na velocidade de estabelecer a conexão de rede, e não no processamento de dados. O volume de dados processado pelo awk costuma ser pequeno, e o overhead de desempenho dele é desprezível em computadores modernos.

Comparada às linguagens compiladas, shell/awk tem outras vantagens:

- Arquivos binários são limitados pela arquitetura do conjunto de instruções e pelas dependências do sistema, exigindo distribuição para diferentes sistemas/conjuntos de instruções/bibliotecas de dependência, enquanto o código em shell/awk roda em quase todos os sistemas.
- Nas plataformas de deploy-alvo, o código em texto é mais transparente que binários executáveis, o que facilita o entendimento por parte do usuário, a detecção de adulterações e a modificação de parâmetros — ou até o ajuste do comportamento modificando o código em tempo de execução.

#### Por que não usar JS/TS/Python e outras linguagens de script

- **Baixa taxa de pré-instalação:** shell/awk costuma vir com o sistema operacional, enquanto JavaScript/TypeScript/Python exigem instalação adicional.
- **Tempo de partida longo:** os ambientes de runtime dessas três têm tempos de partida maiores que o do shell/awk, o que pode virar gargalo em cenários que exigem resposta rápida.
- **Problemas de compatibilidade:** os runtimes de Python e JavaScript têm compatibilidade ruim em Linux baseado em musl.
- **Eficiência no processamento de texto:** o awk é muito eficiente em processamento de texto.


## Estratégia multilíngue

O núcleo do X-CMD é Shell/AWK, mas não se limita a isso.
Para cada cenário, o X-CMD escolhe a linguagem de implementação mais adequada:
- Ferramentas binárias: baixadas e executadas via [pkg](/pt-br/pkg/.md).
- Cenários complexos: a limpeza de HTML usa Deno (TypeScript) para garantir correção e eficiência.
- Desenvolvimento de módulos: combina Shell/AWK com outras linguagens, equilibrando desempenho e manutenibilidade.

### Exemplo
O `x html clean` usa Deno porque:
- O processamento por regex tem limitações.
- O volume de dados HTML é grande e exige processamento eficiente.
- O Deno oferece segurança de runtime melhor.


## X-CMD como biblioteca de ferramentas Shell: samba dos recursos que faltam aos scripts SHELL modernos

O X-CMD é também uma biblioteca moderna de ferramentas Shell, que oferece:
- Capacidade de parsing de JSON/YAML.
- Componentes de UI de terminal.
- Interface consistente de invocação de comandos.

> Nota: antes da v1, a estabilidade da interface não é garantida. Recomendamos focar no uso dos módulos em vez de depender diretamente da interface da biblioteca.


## Princípios de design

O design dos módulos do X-CMD segue três princípios:

::::ul
:::li Orientado a UI
Experiência de interação com comandos aprimorada, como em [`ps`](/pt-br/mod/ps.md) e [`docker`](/pt-br/mod/docker.md)
:::
:::li Orientado a IA
LLM integrado que oferece interação inteligente, veja [IA-LLM](/pt-br/start/ai-llm.md)
:::
:::li Exploração contínua
Otimização contínua de comandos e módulos
:::
::::


## Componentes centrais

### Gerenciador de pacotes leve [pkg](/pt-br/pkg/.md)
Suporta a instalação de:
- Ferramentas de CLI comuns (jq, busybox, ffmpeg etc.)
- CLI moderna (yq, exa, bat etc.)
- Diversos runtimes (python, node, java etc.)
- Diversas aplicações e ferramentas

Cerca de 570 ferramentas foram reunidas e são atualizadas continuamente. Levando em conta o ambiente de rede na China, todos os recursos são hospedados tanto na China quanto no exterior para garantir uma experiência de uso consistente.

### CLI de serviços em nuvem e IA

::::ul
:::li CLI de plataformas Git
- [`gh`](/pt-br/mod/gh.md) - GitHub CLI, menor e mais poderosa que a versão oficial em Go
- [`gt`](/pt-br/mod/gt.md) - suporte ao Gitee
- [`gl`](/pt-br/mod/gl.md), [`cb`](/pt-br/mod/cb.md) - GitLab e Codeberg (concluídos, aguardando teste e lançamento)
:::
:::li Módulos de IA
- [`openai`](/pt-br/mod/openai.md), [`gemini`](/pt-br/mod/gemini.md) - acesso a LLM
- [`txt`](/pt-br/mod/txt.md), [`tran`](/pt-br/mod/tran.md), [`co`](/pt-br/mod/co.md) - integração de processos da linha de comando
:::
:::li CLI de APIs de nuvem pública
Em desenvolvimento, exige testes abrangentes antes do lançamento
:::
::::


### Aprimoramentos de comandos comuns

- [`x git`](/pt-br/mod/git.md), [`x githook`](/pt-br/mod/githook.md), [`x gitconfig`](/pt-br/mod/gitconfig.md)
- [`x cd`](/pt-br/mod/cd.md) - [módulo cd](/pt-br/mod/cd.md), parecido com o `autojump` e o `z`, mas escrito em shell/awk

### Outros módulos

- [`x theme`](/pt-br/mod/theme.md) - [módulo theme](/pt-br/mod/theme.md), gerenciador de temas leve que suporta bash/dash/ash/zsh
- [`x hub`](/pt-br/mod/hub.md) - [módulo hub](/pt-br/mod/hub.md), plataforma de publicação e deploy de scripts (em breve)
- [`x ws`](/pt-br/mod/ws.md) - [módulo ws](/pt-br/mod/ws.md), ferramenta de gerenciamento do ambiente de projeto que combina [env](/pt-br/mod/env.md)/[pkg](/pt-br/pkg/.md)


## Aprimoramento, não substituição: colaboração com os comandos nativos

Os módulos do X-CMD não foram desenhados para substituir por completo os comandos nativos, mas para aprimorá-los e complementá-los. O X-CMD foca em melhorar a experiência das funções mais usadas por meio de mecanismos flexíveis de extensão, oferecendo interação mais conveniente e funcionalidade mais poderosa.

O x-cmd não tenta substituir por completo os comandos nativos pelos seguintes motivos:

- **Cobertura de funcionalidades incompleta:** cada atualização de versão dos comandos nativos pode introduzir incompatibilidades. Embora o x-cmd atualize com mais frequência, ele não encapsula (e não precisa encapsular) todas as funções dos comandos nativos. O x-cmd foca em melhorar a experiência das funções mais usadas (cerca de 20%), em vez de buscar uma replicação funcional completa.
- **Não substitui por completo a estabilidade dos comandos nativos:** os comandos nativos instalados em nível de sistema normalmente priorizam a estabilidade. O x-cmd foca mais em oferecer interação mais conveniente e aprimoramento da experiência do usuário, mas isso não significa que possa substituir por completo as vantagens de estabilidade dos comandos nativos.

Aqui, **tomando o módulo [docker](/pt-br/mod/docker.md) como exemplo:**

- O `x docker` consegue executar todos os subcomandos do docker, mas o módulo foca principalmente em gerenciar funções comuns como imagens, contêineres, redes e logs.
- Para esses cenários comuns, o x-cmd oferece aliases mais curtos (por exemplo, `img` aponta para `image`; em ambientes interativos, `x docker` pode ser abreviado como `xd`) e aprimoramentos de visualização mais ricos.
- Para cenários de script, os comandos nativos do `docker` continuam sendo a primeira escolha em condições equivalentes.

**O valor de introduzir o `x docker`:**

1. **Experiência interativa mais amigável:** o x-cmd oferece comandos mais curtos, aliases e aprimoramentos de visualização, simplificando as operações comuns.
2. **Aliviar a pressão das atualizações dos comandos nativos:** os comandos nativos instalados em nível de sistema normalmente atualizam com menos frequência para garantir a estabilidade. O x-cmd pode atualizar com mais frequência, oferecendo aprimoramentos de experiência de usuário e otimizações de script que não são essenciais, sem afetar a estabilidade dos comandos nativos.
3. **Download sob demanda e uso de aprimoramentos de comandos externos:** o x-cmd aproveita as vantagens do script shell para chamar comandos externos de forma conveniente e estender sua funcionalidade. Esses recursos normalmente não são fáceis de integrar a comandos nativos por causa das limitações de tamanho de binário. O x-cmd pode baixar os comandos externos correspondentes sob demanda para obter os aprimoramentos de funcionalidade.

Em resumo, `x docker` e `docker` são duas ferramentas diferentes. Embora demos muita importância ao alinhamento de conceitos no design do `x docker` e evitemos a confusão de ter o mesmo conceito com implementações diferentes, esperamos que os usuários não o vejam como um substituto direto.

Do mesmo modo, os princípios e raciocínios acima podem ser estendidos a outros módulos, como `x git` <sup><code>xg</code></sup> vs `git`, `x lua` vs `lua`

## [Apoie-nos](/pt-br/start/support-us.md)

- O X-CMD é um conjunto grande e interessante de ferramentas que segue a filosofia Unix.
- Meu objetivo é transformá-lo em um conjunto de ferramentas seguro, transparente e poderoso.
- Começou com Bash, mas ganhou forma em shell/awk, misturando-se sem atrito com os ecossistemas modernos de script, as ferramentas binárias open source, os serviços em nuvem e a IA/LLM.
- Baseado em ambientes Unix/POSIX, o X-CMD se tornará um assistente essencial para quem desenvolve software livre e open source, reunindo a sabedoria coletiva para abrir caminho à imaginação e à criatividade e abrindo possibilidades infinitas.

Agora, convidamos todos a:

- Instalação rápida: `eval "$(curl https://get.x-cmd.com)"`
- Informações de instalação mais detalhadas: [start/install](/pt-br/start/.md)
- Apoie-nos [mais](/pt-br/start/support-us.md) (recomende a amigos, dê um star, assine os serviços do nosso Hub)

Obrigado pelo seu apoio!
