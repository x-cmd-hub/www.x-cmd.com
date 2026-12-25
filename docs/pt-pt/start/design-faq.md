---
url: /pt-pt/start/design-faq.md
---

# Filosofia de Design e FAQ do X-CMD

**X-CMD** é um conjunto de ferramentas de linha de comandos multifuncional, com um núcleo de **funções de biblioteca em POSIX Shell**, que oferece funcionalidade básica e reutilizável para Bash / ZSH / ASH / DASH e outros shells.

## Conceitos centrais

::::ul
:::li Experiência sem instalação
Usa ferramentas como abrir uma página web, sem precisar de instalar dependências complexas antes
:::
:::li Leve e portátil
O tar.gz tem só 1.5MB e o pacote completo apenas 3MB — menor do que muitas imagens
:::
:::li Segurança em primeiro lugar
- Pacotes oficiais curados, com compressão secundária em xz
- Suporte a sandbox (Docker Snap, sandbox-exec etc.)
:::
:::li Sem precisar de root
Instalação no nível do utilizador, sem afetar o ambiente do sistema
:::
::::

## Sistema de módulos

O X-CMD organiza a funcionalidade em módulos, com **mais de 100 módulos** disponíveis publicamente:

::::ul
:::li Biblioteca base em POSIX Shell
Funções universais para ambientes com diferentes shells
:::
:::li Melhoramento de comandos nativos
Embrulha e aprimora comandos do sistema, como [`x id`](/pt-pt/mod/id.md) e [`x uname`](/pt-pt/mod/uname.md)
:::
:::li Gestão de ferramentas binárias
Resolve dependências automaticamente via [`env/pkg`](/pt-pt/mod/env.md), sem precisar de root
:::
:::li Assistente de instalação de software
O módulo [`install`](/pt-pt/mod/install.md) reúne os métodos de instalação mais comuns de software
:::
:::li Gestor de temas
O [`theme`](/pt-pt/mod/theme.md) oferece gestão de temas entre shells
:::
:::li Outros aprimoramentos
Extensões para Docker, ferramentas de invocação de IA e muito mais
:::
::::

📚 [Ver a lista completa de módulos](/pt-pt/mod/.md)

## Problemas centrais resolvidos

::::ul
:::li Gestão e isolamento de dependências
Os módulos preparam as dependências a pedido, sem afetar o ambiente do sistema
:::
:::li Execução segura em sandbox
Garante a segurança ao executar código de alto risco
:::
:::li Suporte sem root
Instala ferramentas em ambientes sem acesso root
:::
:::li Estilo de CLI unificado
A estrutura de subcomandos melhora a usabilidade
:::
:::li Interação leve com APIs de nuvem
Simplifica as chamadas de API entre plataformas
:::
:::li Aceleração por espelhos e proxy transparente
Otimiza a experiência de obtenção de software na China
:::
::::

## Perguntas frequentes

### O X-CMD é desenvolvido apenas com Shell?

Não. O núcleo usa POSIX Shell + AWK, mas escolhe a melhor solução conforme o requisito. Por exemplo, o módulo [`html`](/pt-pt/mod/html.md) usa Deno para tarefas complexas.

### Por que POSIX Shell?

| Vantagem | Descrição |
|-----------|-------------|
| Leve e eficiente | Baixo consumo de recursos, adapta-se a mais ambientes |
| Arranque rápido | Resposta imediata |
| Implantação fácil | Menos de 3MB, sem instalação complexa |
| Compatibilidade ampla | Adapta-se aos shells de Alpine, BSD e outros sistemas |

Comparação: a primeira solução POC em TypeScript tinha cerca de 30MB comprimidos e um tempo de arranque de aproximadamente 100ms.

Ao longo de três anos, estudámos a fundo como escrever código estável e eficiente em diferentes POSIX Shells. Mesmo em ambientes sem `libcurse`, `tput`, `jq` ou `yq`, conseguimos interfaces interativas eficientes e capacidades de processamento de dados.

### Como o X-CMD incorpora a filosofia Unix — um comando que aprofunda numa só tarefa?

Às vezes as pessoas veem o x-cmd a combinar muitos comandos primitivos e supõem que isso viola a filosofia Unix. Vou explicar o meu raciocínio.

**Aprofundar numa só coisa é ótimo. Mas e se a minha tarefa precisar de vários comandos?**

A filosofia Unix de que as pessoas falam é, na verdade, um princípio de design para dividir a funcionalidade entre comandos. Não é um princípio de resolução de problemas, e com certeza não é o único.

O objetivo da filosofia Unix é que cada comando aprofunde no seu próprio domínio e depois se integre por pipes, ficheiros, IPC e afins para resolver tarefas. Isto funciona bem há décadas.

Colocar essa filosofia em prática exige um nó de ligação forte — um programador inteligente e bem instruído, combinado com uma linguagem de cola forte — e é um ponto que muitos puristas da filosofia Unix, que questionam o x-cmd, tendem a deixar de lado.

**O x-cmd é antes de tudo uma biblioteca de shell; o shell é a linguagem de cola nativa do sistema; o trabalho de uma biblioteca de shell é ser uma boa cola.**

Foi algo que percebi em 2022 e é o que tenho feito desde então. Cada módulo do x-cmd está essencialmente a fazer essa única coisa — colar ferramentas espalhadas usando o shell, a linguagem de cola que já vem com o sistema.

**Além de colar, o x-cmd e os seus módulos são, na verdade, um desenvolvimento ulterior da filosofia Unix.**

Antes de seguir, vamos falar sobre como definir "uma coisa".

Do ponto de vista da implementação de documentos em roff, o comando `man` é uma bagunça — deveria ser, de facto, roff, find e vi compostos juntos. Mas, se olhares pela perspetiva das necessidades do utilizador, o utilizador só quer ler um manual. Ele não precisa de saber o que é roff (eu apostaria que 99% dos utilizadores de `man` não têm a menor ideia do que é a sintaxe roff ou as macros mom — eu próprio só vim a saber que o formato se chamava roff porque o design de shell do x-cmd quer ficar perto das convenções nativas, o que me obrigou a curar muitos man pages).

Então o maior valor da filosofia Unix, do ponto de vista do utilizador e da tarefa, é redesenhar o modelo mental mais simples do que resolve o problema básico do utilizador. É esse modelo mental que o design de uma ferramenta deve ter. Os módulos do x-cmd — e os "supermódulos" construídos a partir dos módulos básicos — são concebidos a pensar nessa ideia.

Claro, a filosofia Unix oferece mais do que isso. Do lado da engenharia, ela traz vantagens reais.

Por exemplo, tomemos os meus binários clientes de github, gitee e wikipedia. Nos três, a parte em comum é o tratamento do protocolo de rede. Existem muitas formas de tratar essa parte partilhada — bibliotecas partilhadas carregadas dinamicamente, por exemplo. Mas com shell, essa parte partilhada é apenas o comando `curl`. Os módulos `gh` (github), `gt` (gitee) e `wkp` (wikipedia) do x-cmd não contêm nada além de wrappers de shell dessas APIs, um pouco de processamento e uma visualização leve. É assim que mais de 300 módulos cabem em 1.5MB. Um projeto típico em Go ou Rust, mesmo só com um `wkp` equivalente, já passaria de 3MB sozinho.

Então, no fim das contas, o x-cmd não se limita a entender a filosofia Unix no seu próprio design — leva o valor de engenharia dessa filosofia a um nível bem alto, e o ganho concreto é caber mais de 300 módulos em 1.5MB.

### Isto viola os princípios do KISS?

KISS (Keep It Simple, Stupid) é uma consideração central, mas não é dogma.

**Design do namespace**:
- O X-CMD converge os comandos sob o namespace `x`, parecido com `docker run`, `go run` ou `npx`
- Evita empilhar todas as funções juntas
- Antes foi tentado o mecanismo `import` (o comando interno `xrc`), mas ele acabava por causar conflitos e poluição de ambiente com facilidade

**Tamanho e eficiência de instalação**:
- O `tar.gz` tem só 1.5MB e o pacote completo 3MB
- As primeiras tentativas de download a pedido em ficheiro único deram uma má experiência em redes instáveis
- É possível adotar `tar.xz` no futuro para reduzir ainda mais o tamanho

**Transparência do código e compatibilidade**:
- Usa o comando `source` para carregar o código
- Usa apenas um subconjunto curado de recursos do POSIX Shell
- Validado em várias distribuições principais

### Isto viola o "um comando faz uma coisa"?

`x` deve ser entendido como um **namespace**, e não como um comando único.

::::ul
:::li Analogia
- Shell comparado ao Python
- Sistema de módulos do X-CMD = biblioteca padrão do Python
- Sistema `pkg` e `hub` ≈ `pip`
:::
:::li Evitar conflitos de nome
Todas as funções convergem sob o namespace `x`, o que reduz conflitos de nome com comandos do sistema ou ferramentas de terceiros
:::
:::li Reduzir a carga cognitiva
A terminologia é introduzida com cuidado, tentando seguir convenções existentes, como o módulo [`tldr`](/pt-pt/mod/tldr.md)
:::
:::li Liberdade e segurança na extensão
Tomando o módulo `docker` como exemplo:
- Garante que os comandos estendidos não entrem em conflito com o uso dos comandos nativos
- Os utilizadores podem escolher livremente os comandos oficiais ou o `x docker`
- Um design cuidadoso e voltado para o futuro evita conflitos potenciais
:::
::::

### Demasiadas funções para memorizar?

Não é preciso lembrar todos os comandos:
- Usa a função de pesquisa na documentação
- Usa o módulo [`tldr`](/pt-pt/mod/tldr.md) para ver exemplos rapidamente
- Usa a conclusão automática com <kbd>Tab</kbd> para explorar os comandos
- Vê os vídeos de tutorial para entender o uso por cenário

### Para quem é o X-CMD?

::::ul
:::li Desenvolvedores
Desenvolvedores que gostam de usar a linha de comandos para melhorar a eficiência
:::
:::li Profissionais de operações
Quem precisa de trabalho multiplataforma em ambiente sem root
:::
:::li Integradores de ferramentas
Utilizadores que querem uma cadeia de ferramentas unificada
:::
::::

### Quão difícil é começar?

Operações na linha de comandos não são complexas. O X-CMD oferece uma curva de aprendizagem suave para quem está a chegar à linha de comandos, por meio do encapsulamento em Shell.

### Sistemas compatíveis?

- **Linux** - suporte principal
- **macOS** - suporte principal
- **Windows** - tem suporte a Git-Bash e WSL (WSL é o recomendado)

### Existe suporte da comunidade?

Sim, a [comunidade no GitHub e os grupos no WeChat](/pt-pt/start/community.md) — és bem-vindo a participar.

> A nossa FAQ está a melhorar continuamente. Contribuições pelo [GitHub Issues](https://github.com/x-cmd/x-cmd/issues) são bem-vindas.

### Shell e awk puros — o desempenho não será mau, e não vai desperdiçar energia?

Ainda não executei benchmarks rigorosos sobre isso — vou chegar lá. Mas posso esboçar por que razão o x-cmd não enfrenta diretamente esses problemas.

1. A maior parte do que o x-cmd cola é limitada por I/O, muitas vezes I/O de rede. Nessas tarefas a espera de rede domina (200ms–2s); o processamento de strings do shell fica, no máximo, a poucos ms em comparação.

2. Mesmo em domínios onde o C e companhia brilham, o shell não é necessariamente mais lento.

   Toda tarefa disparada como um processo de shell paga um custo de fork/exec — normalmente 3–10ms. Mas uma tarefa trivial escrita em shell puro pode terminar em menos de 1ms de computação. Isto não é o shell a vencer o C — é que não existe custo de arranque por chamada.

   Como exemplo concreto: o módulo `x date` é escrito em shell puro. Não estamos a reinventar a roda; só não queremos que cada linha de log de um script de longa duração pague 3ms por uma chamada externa de `date`. O `x date` devolve precisão de milissegundo em cerca de 0.1ms — adequado a scripts que correm vários subpipes.

3. **Sobre a memória** — o processo de shell em si é minúsculo (alguns MB), e o x-cmd carrega os módulos via `source` apenas a pedido, então a sua pegada de memória residente é ainda menor.

   Mais importante: quando um processo de shell termina a sua tarefa e sai, as bibliotecas carregadas dinamicamente e a memória que ocupavam também são libertadas. Esse é um paradigma fundamentalmente diferente do de aplicações JS / Python / Go / Rust de longa duração — esses processos costumam executar por horas ou até dias, com a memória a crescer ao longo do tempo.

   Compara o OpenClaw com o `x claw`: o `x claw` faz o trabalho compondo processos de vida curta, apoiando-se nos mesmos mecanismos estáveis que o SO tem vindo a aperfeiçoar há meio século — isolamento de processos, carregamento a pedido e libertação de memória quando o processo sai. O crescimento e a acumulação de memória que se verificam em processos de longa duração como o OpenClaw — e os problemas em cascata de compressão de memória e pressão de swap que vêm depois — são contornados por design no caminho do `x claw`.

4. E, por fim, as cargas pesadas em CPU? Acelera com binários. É aí que entra o sistema curado do x pkg — um conjunto de pacotes sem root que se pode pensar como os módulos binários que preparámos para o ecossistema do x-cmd.

5. Juntando os pontos acima: arranque mais rápido, nenhum fork de processo desnecessário, o caminho mais rápido escolhido por cenário e uma libertação de memória mais completa — no geral, o consumo de energia cai.

### O x-cmd só conhece shell/awk?

Por exemplo, o [módulo ajv](/pt-pt/mod/ajv.md) usado para validar JSON / YAML é um wrapper sobre a biblioteca ajv via Deno, com as flags de inicialização controladas pelo shell.

E depois há os mais de 600 pacotes de pkg que selecionámos e verificámos pessoalmente, cheios de binários nascidos para a eficiência — o ecossistema do x-cmd consegue trazê-los a pedido, com segurança.

### Não quero binários instalados automaticamente — posso desligar o x pkg?

1. Primeiro um esclarecimento: o x-cmd na verdade não faz "instalação em nível de sistema". O que chamamos de "download a pedido" é apenas trazer os pacotes do x pkg para `~/.x-cmd/pkg/` para uso na sessão atual — o ambiente do teu sistema fica intacto.

   Se mesmo esse tipo de "download para o diretório do utilizador, uso dentro da sessão atual" for demais, podes desligá-lo na tua configuração — entendemos perfeitamente o raciocínio de segurança. Uma vez desligado, o x-cmd não descarrega nada por conta própria; só quando executares de facto um módulo que precisa de um binário específico é que o x-cmd sai de forma segura e te diz exatamente qual binário instalar para continuar.

2. O x pkg não é brew, e não é apt. Sem estado global, sem daemon; o que é descarregado automaticamente vem sempre do nosso conjunto de x pkg curado à mão, nunca de um projeto open source aleatório. Toda ação é auditável, e desinstalar é só "apagar um diretório". É também por isso que mantemos o total de pacotes do x pkg estritamente sob controlo — cada inclusão é avaliada e revisada por nós.

3. A segurança do x pkg é mantida em conjunto pela comunidade — publicamos cada decisão de adoção (seleção / verificação / aceitação / monitorização), e os utilizadores podem indicar novos candidatos ou questionar a justificativa dos existentes. É o oposto do modelo "publica-e-depois-revisa" do npm.

### Criaste o x pkg porque gosta de reinventar a roda?

Não. É bem o contrário. De 2022 a 2023 eu observava este domínio à procura de uma alternativa melhor. Antes de o x pkg existir, os pacotes do x-cmd eram builds estáticos — bem como as caixas de ferramentas pessoais que muitos profissionais de operações montam por conta própria.

Eu acreditava que o x-cmd precisava de um gestor de pacotes leve. O objetivo dele é: quando um script encontra um recurso que não tem, não deve parar e exigir que o utilizador instale esse recurso, nem obrigar o utilizador a instalar de antemão todos os binários dependentes (mesmo que o utilizador só use uma fração deles). Acreditamos que a melhor solução é a pedido.

Além disso, comparado com os gestores de pacotes tradicionais, o x pkg assume uma postura diferente quanto ao empacotamento. Somos favoráveis a builds estáticos e ao menor número de dependências possível. É claro que, para pacotes grandes e partilhados, ainda separamos as coisas — se um pacote precisa de Python, por exemplo, separamos o pacote de recurso do pacote da biblioteca padrão do Python e descarregamos cada um a pedido. Mas não quero fragmentar o pkg em bocados minúsculos só por granularidade fina, arrastando uma montanha de gestão de dependências em nível de patch. É uma questão de grau. Felizmente, com a ascensão do Rust e do Go, builds estáticos tornaram-se quase um padrão para novas aplicações de CLI.

A parte mais lamentável de toda essa cadeia de decisões é que só descobri o pixi por volta de meados de 2024. Algumas das escolhas de design e de eficiência do pixi diferem das minhas, mas, se eu o conhecesse antes de implementar o x pkg, é bem provável que o teria usado diretamente e colocado os pacotes de que precisava no conda-forge.

## Qual é o mecanismo de sandbox do x-cmd?

Estou a pensar em introduzir sandboxing padrão para o pkg. Mas ainda não decidi, por alguns motivos:

- a curadoria do pkg já oferece uma camada de proteção;
- o sandboxing adiciona custo de arranque, o que não combina com caminhos sensíveis ao arranque;
- colocar um pkg externo em sandbox exige entender completamente todos os casos de borda dele — senão traz problemas desnecessários para os utilizadores e para a comunidade de desenvolvedores daquele pkg.

**Hoje:**
Já executamos alguns scripts JS dentro de sandboxes do Deno, incluindo o ajv para validação de JSON e YAML e alguns utilitários de Playwright para converter HTML em Markdown. Sabemos exatamente onde estão os limites desses recursos, então aplicamos as restrições de sandbox correspondentes. Mesmo que um pacote traga um dia uma vulnerabilidade, os controlos de permissão do sandbox conseguem impedir de forma efetiva a sua exploração (por exemplo, sem I/O de ficheiro não autorizado, sem criar processos novos).

**Futuro:**
Para os caminhos de longa duração que não são sensíveis ao arranque, vamos trazer os mecanismos nativos de sandbox do macOS e do Linux.

Em 2025 já tínhamos feito bastante trabalho de design e prototipagem no módulo `sb`. Entre os resultados, o `x mac sb` é um dos wrappers de `sandbox-exec` mais maduros no macOS. Fica atento.

## Por que dar suporte ao Windows?

Em certo momento, firmou-se uma atitude no mundo open source: "Windows não dá conta", e por isso os projetos se recusam a dar suporte ao Windows (embora dar suporte às vezes exija um esforço de engenharia sério).

Entendo como, ao longo dos últimos vinte anos, alguns utilizadores transformaram a própria discordância com a Microsoft em rejeição do ecossistema Windows.

A minha visão é: utilizadores de Windows e a Microsoft são coisas diferentes e devem ser consideradas separadamente. Claro, se essa for a decisão da sua comunidade, respeitamos.

Aqui vou só expor a visão do x-cmd: quero que todos possam usar um único conjunto de primitivas de comando em Windows, Linux e macOS, e entrar com folga no ecossistema POSIX / GNU. E, como um dos utilizadores do x-cmd, eu adoraria ligar de vez em quando a minha configuração de jogos no Windows e, entre uma partida e outra, abrir o `x claw` a partir do Git-Bash com os mesmos hábitos que tenho em macOS / Linux — para conversar com o meu agente e com o GitHub.

Por isso respeito profundamente o trabalho do msys2 e do mingw — mesmo que os módulos do x-cmd tenham esbarrado em muitas asperezas durante o trabalho de compatibilidade, quando inverto a perspetiva vejo o quanto de esforço de engenharia o msys2 e o mingw investiram para levar POSIX a um sistema projetado de forma tão diferente.
