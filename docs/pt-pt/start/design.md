---
url: /pt-pt/start/design.md
---

# Visão geral do design do X-CMD

O X-CMD é um conjunto modular de ferramentas de linha de comandos desenvolvido com **POSIX Shell** e **AWK**, otimizado para as exigências da era da nuvem.
Ele inclui um [gestor de pacotes](/pt-pt/pkg/.md) que não exige privilégios de root, o que permite descarregar a pedido e integrar ferramentas binárias open source para estender a funcionalidade e melhorar o desempenho.

O objetivo de design do X-CMD: **melhorar as capacidades da linha de comandos em vez de substituir por completo as ferramentas existentes**, alcançando extensibilidade por meio de uma modularidade flexível.


## Aprimoramentos de funcionalidade


::::ul
:::li Melhoramento de comandos tradicionais
Extensões encapsuladas para comandos POSIX comuns:
- [`x uname`](/pt-pt/mod/uname.md) - saída mais apresentável, para melhorar a legibilidade
- [`x cd`](/pt-pt/mod/cd.md) - [módulo cd](/pt-pt/mod/cd.md), troca de diretório melhorada com suporte a salto rápido
:::
:::li Download de ferramentas a pedido
O gestor de pacotes integrado cobre os cenários mais comuns:
- [`x jq`](/pt-pt/mod/jq.md) - oferece processamento interativo de JSON combinado com o [fzf](/pt-pt/pkg/fzf.md)
:::
:::li Acesso a serviços em nuvem e IA
Acesso a serviços em nuvem implementado por meio do encapsulamento de `curl`:
- [`x gh`](/pt-pt/mod/gh.md) - [módulo gh](/pt-pt/mod/gh.md), gestão do GitHub com uma interface amigável
- [`x gl`](/pt-pt/mod/gl.md), [`x gt`](/pt-pt/mod/gt.md), [`x cb`](/pt-pt/mod/cb.md) - [módulo gl](/pt-pt/mod/gl.md), [módulo gt](/pt-pt/mod/gt.md), [módulo cb](/pt-pt/mod/cb.md) para GitLab, Gitee e Codeberg
- [`x tldr`](/pt-pt/mod/tldr.md) - [módulo tldr](/pt-pt/mod/tldr.md), consulta rápida de exemplos de comandos
- [`x openai`](/pt-pt/mod/openai.md), [`x gemini`](/pt-pt/mod/gemini.md) - [módulo openai](/pt-pt/mod/openai.md), [módulo gemini](/pt-pt/mod/gemini.md) para acesso a LLM
:::
::::


## Estudo de caso: o módulo tping

O [módulo tping](/pt-pt/mod/tping.md) é um exemplo típico da filosofia de design do X-CMD.

### Estrutura do módulo
O `tping` é composto por três partes:
1. **Recolha de dados (run)**: usa `curl` para obter os dados da ligação Telnet, trata erros e oferece downloads alternativos.
2. **Análise dos dados (parse)**: usa AWK para processar os dados, unificar formatos e garantir compatibilidade entre plataformas.
3. **Visualização dos dados (vis)**: tem suporte a CSV, TSV, JSON, mapas de calor, gráficos de barras e outros formatos para a análise do utilizador.

Implementação completa: [código-fonte do tping](https://github.com/x-cmd/x-cmd/tree/main/mod/tping).

### O POSIX SHELL é ineficiente? Por que usar shell/awk? Por que não desenvolver com Rust/Go?

Muita gente questiona a eficiência de shell/awk, mas para ferramentas como o `tping`, os gargalos de desempenho estão sobretudo na velocidade de estabelecer a ligação de rede, e não no processamento de dados. O volume de dados processado pelo awk costuma ser pequeno, e a sobrecarga de desempenho dele é desprezível em computadores modernos.

Comparado com as linguagens compiladas, shell/awk tem outras vantagens:

- Os ficheiros binários são limitados pela arquitetura do conjunto de instruções e pelas dependências do sistema, exigindo distribuição para diferentes sistemas/conjuntos de instruções/bibliotecas de que dependem, enquanto o código em shell/awk corre em quase todos os sistemas.
- Nas plataformas-alvo de deploy, o código em texto é mais transparente do que binários executáveis, o que facilita o entendimento por parte do utilizador, a deteção de adulterações e a modificação de parâmetros — ou até o ajuste do comportamento modificando o código em tempo de execução.

#### Por que não usar JS/TS/Python e outras linguagens de script

- **Taxa de pré-instalação baixa:** o shell/awk costuma vir com o sistema operativo, enquanto JavaScript/TypeScript/Python exigem instalação adicional.
- **Tempo de arranque longo:** os ambientes de runtime dessas três têm tempos de arranque maiores que o do shell/awk, o que pode tornar-se um gargalo em cenários que exigem resposta rápida.
- **Problemas de compatibilidade:** os runtimes de Python e JavaScript têm uma compatibilidade reduzida em Linux baseado em musl.
- **Eficiência no processamento de texto:** o awk é muito eficiente em processamento de texto.


## Estratégia multilingue

O núcleo do X-CMD é Shell/AWK, mas não se limita a isso.
Para cada cenário, o X-CMD escolhe a linguagem de implementação mais adequada:
- Ferramentas binárias: descarregadas e executadas via [pkg](/pt-pt/pkg/.md).
- Cenários complexos: a limpeza de HTML usa Deno (TypeScript) para garantir correção e eficiência.
- Desenvolvimento de módulos: combina Shell/AWK com outras linguagens, equilibrando desempenho e manutenibilidade.

### Exemplo
O `x html clean` usa Deno porque:
- O processamento por regex tem limitações.
- O volume de dados HTML é grande e exige processamento eficiente.
- O Deno oferece segurança de runtime melhor.


## X-CMD como biblioteca de ferramentas Shell: acrescenta as funcionalidades que faltam aos scripts SHELL modernos

O X-CMD é também uma biblioteca moderna de ferramentas Shell, que oferece:
- Capacidade de análise de JSON/YAML.
- Componentes de UI de terminal.
- Interface consistente de invocação de comandos.

> Nota: antes da v1, a estabilidade da interface não é garantida. Recomendamos focar no uso dos módulos em vez de depender diretamente da interface da biblioteca.


## Princípios de design

O design dos módulos do X-CMD segue três princípios:

::::ul
:::li Orientado a UI
Experiência de interação com comandos melhorada, como em [`ps`](/pt-pt/mod/ps.md) e [`docker`](/pt-pt/mod/docker.md)
:::
:::li Orientado a IA
LLM integrado que oferece interação inteligente, consulta [IA-LLM](/pt-pt/start/ai-llm.md)
:::
:::li Exploração contínua
Otimização contínua de comandos e módulos
:::
::::


## Componentes centrais

### Gestor de pacotes leve [pkg](/pt-pt/pkg/.md)
Permite instalar:
- Ferramentas de CLI comuns (jq, busybox, ffmpeg etc.)
- CLI moderna (yq, exa, bat etc.)
- Diversos runtimes (python, node, java etc.)
- Diversas aplicações e ferramentas

Cerca de 570 ferramentas foram reunidas e são atualizadas continuamente. Tendo em conta o ambiente de rede na China, todos os recursos são alojados tanto na China quanto no exterior para garantir uma experiência de uso consistente.

### CLI de serviços em nuvem e IA

::::ul
:::li CLI de plataformas Git
- [`gh`](/pt-pt/mod/gh.md) - GitHub CLI, menor e mais poderosa do que a versão oficial em Go
- [`gt`](/pt-pt/mod/gt.md) - suporte ao Gitee
- [`gl`](/pt-pt/mod/gl.md), [`cb`](/pt-pt/mod/cb.md) - GitLab e Codeberg (concluídos, aguardando teste e lançamento)
:::
:::li Módulos de IA
- [`openai`](/pt-pt/mod/openai.md), [`gemini`](/pt-pt/mod/gemini.md) - acesso a LLM
- [`txt`](/pt-pt/mod/txt.md), [`tran`](/pt-pt/mod/tran.md), [`co`](/pt-pt/mod/co.md) - integração de processos da linha de comandos
:::
:::li CLI de APIs de nuvem pública
Em desenvolvimento, exige testes abrangentes antes do lançamento
:::
::::


### Aprimoramentos de comandos comuns

- [`x git`](/pt-pt/mod/git.md), [`x githook`](/pt-pt/mod/githook.md), [`x gitconfig`](/pt-pt/mod/gitconfig.md)
- [`x cd`](/pt-pt/mod/cd.md) - [módulo cd](/pt-pt/mod/cd.md), parecido com o `autojump` e o `z`, mas escrito em shell/awk

### Outros módulos

- [`x theme`](/pt-pt/mod/theme.md) - [módulo theme](/pt-pt/mod/theme.md), gestor de temas leve que tem suporte a bash/dash/ash/zsh
- [`x hub`](/pt-pt/mod/hub.md) - [módulo hub](/pt-pt/mod/hub.md), plataforma de publicação e deploy de scripts (em breve)
- [`x ws`](/pt-pt/mod/ws.md) - [módulo ws](/pt-pt/mod/ws.md), ferramenta de gestão do ambiente de projeto que combina [env](/pt-pt/mod/env.md)/[pkg](/pt-pt/pkg/.md)


## Melhoramento, não substituição: colaboração com os comandos nativos

Os módulos do X-CMD não foram desenhados para substituir por completo os comandos nativos, mas para aprimorá-los e complementá-los. O X-CMD foca em melhorar a experiência das funções mais usadas por meio de mecanismos flexíveis de extensão, oferecendo interação mais conveniente e funcionalidade mais poderosa.

O x-cmd não tenta substituir por completo os comandos nativos pelos seguintes motivos:

- **Cobertura de funcionalidades incompleta:** cada atualização de versão dos comandos nativos pode introduzir incompatibilidades. Embora o x-cmd atualize com mais frequência, ele não encapsula (e não precisa de encapsular) todas as funções dos comandos nativos. O x-cmd foca em melhorar a experiência das funções mais usadas (cerca de 20%), em vez de procurar uma replicação funcional completa.
- **Não substitui por completo a estabilidade dos comandos nativos:** os comandos nativos instalados em nível de sistema normalmente priorizam a estabilidade. O x-cmd foca mais em oferecer interação mais conveniente e melhoramento da experiência do utilizador, mas isso não significa que possa substituir por completo as vantagens de estabilidade dos comandos nativos.

Aqui, **tomando o módulo [docker](/pt-pt/mod/docker.md) como exemplo:**

- O `x docker` consegue executar todos os subcomandos do docker, mas o módulo foca principalmente em gerir funções comuns como imagens, contentores, redes e logs.
- Para esses cenários comuns, o x-cmd oferece aliases mais curtos (por exemplo, `img` aponta para `image`; em ambientes interativos, `x docker` pode ser abreviado como `xd`) e aprimoramentos de visualização mais ricos.
- Para cenários de script, os comandos nativos do `docker` continuam a ser a primeira escolha em condições equivalentes.

**O valor de introduzir o `x docker`:**

1. **Experiência interativa mais amigável:** o x-cmd oferece comandos mais curtos, aliases e aprimoramentos de visualização, simplificando as operações comuns.
2. **Aliviar a pressão das atualizações dos comandos nativos:** os comandos nativos instalados em nível de sistema normalmente atualizam com menos frequência para garantir a estabilidade. O x-cmd pode atualizar com mais frequência, oferecendo aprimoramentos de experiência de utilizador e otimizações de script que não são essenciais, sem afetar a estabilidade dos comandos nativos.
3. **Download a pedido e uso de aprimoramentos de comandos externos:** o x-cmd aproveita as vantagens do script shell para chamar comandos externos de forma conveniente e estender a sua funcionalidade. Esses recursos normalmente não são fáceis de integrar a comandos nativos por causa das limitações de tamanho de binário. O x-cmd pode descarregar os comandos externos correspondentes a pedido para obter os aprimoramentos de funcionalidade.

Em resumo, `x docker` e `docker` são duas ferramentas diferentes. Embora demos muita importância ao alinhamento de conceitos no design do `x docker` e evitemos a confusão de ter o mesmo conceito com implementações diferentes, esperamos que os utilizadores não o vejam como um substituto direto.

Do mesmo modo, os princípios e raciocínios acima podem ser estendidos a outros módulos, como `x git` <sup><code>xg</code></sup> vs `git`, `x lua` vs `lua`.

## [Apoia-nos](/pt-pt/start/support-us.md)

- O X-CMD é um conjunto grande e interessante de ferramentas que segue a filosofia Unix.
- O meu objetivo é transformá-lo num conjunto de ferramentas seguro, transparente e poderoso.
- Começou com Bash, mas ganhou forma em shell/awk, misturando-se sem atrito com os ecossistemas modernos de script, as ferramentas binárias open source, os serviços em nuvem e a IA/LLM.
- Baseado em ambientes Unix/POSIX, o X-CMD tornar-se-á um assistente essencial para quem se dedica a desenvolver software livre e open source, reunindo a sabedoria coletiva para abrir caminho à imaginação e à criatividade e abrindo possibilidades infinitas.

Agora, convidamos todos a:

- Instalação rápida: `eval "$(curl https://get.x-cmd.com)"`
- Informações de instalação mais detalhadas: [start/install](/pt-pt/start/.md)
- Apoia-nos [mais](/pt-pt/start/support-us.md) (recomenda a amigos, dá um star, assina os serviços do nosso Hub)

Obrigado pelo teu apoio!
