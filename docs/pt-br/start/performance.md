---
url: /pt-br/start/performance.md
---

# Desempenho

Os objetivos de desempenho do X-CMD buscam equilibrar funcionalidade e eficiência:

::::ul
:::li Compatibilidade com sistemas embarcados
Garante a operação tranquila em sistemas Linux embarcados com poucos recursos (como Raspberry Pi 3/4), entregando uma boa experiência de uso. Este é o objetivo principal.
:::

:::li Carregamento rápido
Objetivos para uma partida rápida:
- O tempo de carregamento completo em ambientes interativos não passa de 150ms
- Em ambientes de script não passa de 30ms
- Idealmente, 45ms e 15ms respectivamente em um MacBook M3
:::
::::

Hoje os testes em sistemas embarcados são feitos principalmente no Raspberry Pi 3/4, com recursos relativamente limitados. Depois que o produto se estabilizar, o desempenho será otimizado continuamente. O objetivo do X-CMD é rodar de forma estável em vários dispositivos Linux embarcados e oferecer uma boa experiência de CLI.

## Perspectiva de desempenho: algumas vitórias naturais de arquitetura

No [FAQ de Princípios de Design](/pt-br/start/design-faq#pure-shell-and-awk-wont-performance-be-poor-and-wont-it-waste-power.md) demos uma resposta curta de FAQ. Aqui expandimos esses pontos em perspectivas completas — são raciocínios de arquitetura, e não dados de benchmark.

### A E/O de rede domina; o trabalho de strings do shell não é o gargalo

A maior parte do que o x-cmd cola é limitada por I/O, muitas vezes I/O de rede. Nessas tarefas a espera de rede é o custo dominante (tipicamente 200ms–2s); o processamento de strings do shell no mesmo caminho fica abaixo de 10ms — irrelevante perto da espera de rede.

### O custo de partida é contornado pelo shell puro

Mesmo em domínios onde o C e companhia brilham, o shell não é necessariamente mais lento. Toda tarefa disparada como um processo de shell paga um custo de fork/exec (tipicamente 3–10ms). Mas uma tarefa trivial escrita em shell puro pode terminar em menos de 1ms de computação. Isso não é o shell vencendo o C — é que não existe custo de partida por chamada.

Um exemplo concreto: o módulo `x date`. Nós o implementamos em shell puro — não para reinventar a roda, mas porque em scripts de log de longa duração não queremos que cada linha pague 3ms por uma chamada externa de `date`. O `x date` retorna precisão de milissegundo em cerca de 0.1ms de ponta a ponta, o que é especialmente econômico quando chamado repetidamente em scripts de pipeline com várias etapas.

### Memória: processos de vida curta contra residentes de longa duração

O x-cmd carrega os módulos via `source` apenas sob demanda, então sua resident footprint permanece baixa. Mais importante: quando um processo de shell termina sua tarefa e sai, as bibliotecas carregadas dinamicamente e a memória que ocupavam são liberadas.

Esse é um paradigma fundamentalmente diferente do de aplicações JS / Python / Go / Rust de longa duração — esses processos costumam rodar por horas ou até dias, com a memória crescendo ao longo do tempo.

Compare o [OpenClaw](https://github.com/openclaw/openclaw) com o `x claw`: o `x claw` resolve o serviço compondo processos de vida curta, apoiando-se nos mesmos mecanismos estáveis que o SO vem polindo há meio século — isolamento de processos, carregamento sob demanda e liberação de memória quando o processo sai. O crescimento e o acúmulo de memória que se constroem em processos de longa duração como o OpenClaw — e os problemas em cascata de compressão de memória e pressão de swap que vêm depois — são contornados por design no caminho do `x claw`.

### Caminhos pesados em CPU: o x pkg assume o que sobra

Para cargas pesadas em CPU, o x-cmd se apoia no nosso sistema curado de [x pkg](/pt-br/start/pkg-management.md) — sem root, sob demanda, com cada binário revisado por nós. Isso dá ao x-cmd uma fronteira clara entre "ficar no paradigma do shell" e "ir a fundo em performance nativa".

### O consumo de energia cai junto

Juntando os pontos acima: partida mais rápida, nenhum fork de processo desnecessário, o caminho mais rápido escolhido por cenário e uma liberação de memória mais completa — no geral, o consumo de energia cai.

> O que está acima é raciocínio de arquitetura, não dados rigorosos de benchmark. Números concretos serão publicados separadamente assim que os tivermos.

## Problemas de desempenho no Git-Bash e estratégias de mitigação

A implementação de subshell do Git Bash tem problemas de eficiência, que afetam principalmente a renderização de temas do [módulo theme](/pt-br/mod/theme.md). Foram feitas adaptações para lidar com esse ponto e garantir a experiência de uso.

::::ul
:::li Atualize o Git Bash
Usar versões mais novas do Git Bash (Bash 5 ou superior) pode melhorar o desempenho de forma eficaz, porque os recursos novos reduzem a dependência de comandos externos.
:::
::::

O [módulo theme](/pt-br/mod/theme.md) oferece uma funcionalidade de tema no estilo do oh-my-zsh, mas a renderização do tema e a exibição da UI no terminal no Git-Bash ainda podem ter um leve atraso em máquinas com recursos limitados.

Embora o WSL2 ofereça um ambiente de execução melhor e interoperabilidade de recursos com o Windows, oferecer soluções de execução diretas para sistemas nativos continua crucial. Melhorias contínuas serão feitas para entregar uma experiência mais fluida aos usuários do Git Bash.
