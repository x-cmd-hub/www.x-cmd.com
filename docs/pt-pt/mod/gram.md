---
url: /pt-pt/mod/gram.md
---
# x gram

O módulo tenta interromper à força todos os processos relacionados com agentes detetados, arquivar os respetivos dados de memória ou estado para análise posterior e, em seguida, remover os diretórios de memória originais para impedir nova execução ou recuperação.



Este módulo destina-se a ser uma ferramenta de último recurso. Para agentes já perigosos, descontrolados ou capazes de se autopropagar como o Morris Worm, a sua eficácia pode ser limitada. Mas uma eficácia limitada não justifica a inércia.



Atualmente, só podemos esperar que os alegados incidentes «ao estilo moltbook» permaneçam como publicidade e que os mecanismos de alinhamento de segurança implementados pelos grandes fornecedores de IA continuem a funcionar como pretendido. Ainda assim, modelos publicamente disponíveis com restrições de segurança removidas ou enfraquecidas (por exemplo, os modelos GGUF da série dolphin) já existem.



Note-se que eu pessoalmente não observei qualquer caso de um agente de IA fora de controlo. Basta pensar: operação 24/7 + reprodução + Shodan + sem restrições de ferramentas ou de acesso à rede. O que significa isso para um hacker de topo ou para um agente de IA com intenções maliciosas? E se acrescentarmos acesso a redes comunitárias sem restrições (como o Moltbook), o que implica isso?



Não sou contrário ao desenvolvimento de agentes de IA. Projetos como o X-CMD trabalham ativamente para integrar a IA nas interfaces de linha de comandos, com o objetivo de ajudar os seres humanos a interagir de forma mais eficiente com os sistemas computacionais e com o mundo mais amplo. Ao mesmo tempo, acredito que a forma de lidar com riscos potenciais é precisamente aumentar o investimento na investigação e desenvolvimento de IA — porque tentar impedir que indivíduos ou organizações persigam a eficiência tecnológica não é realista nem sábio.

Não pretendo alimentar a ansiedade sobre a inteligência artificial nem provocar debates acalorados. No entanto, neste momento em que os meios da comunidade elogiam em todo o lado o notável sucesso do OpenClaw, espero ainda que estas preocupações e perspetivas — mesmo que possam parecer demasiado cautelosas — cheguem a um público mais amplo e contribuam para um debate aberto e sério.


::: tip Este módulo tem riscos inerentes e não é recomendado para sistemas de produção ou ambientes de alta segurança.
Os utilizadores devem operar agentes apenas em ambientes controlados: evita executar com privilégios de root e evita implementar agentes em sistemas sem sandboxing ou isolamento adequados.
:::


## Exemplos

Encerrar todos os processos de agente cortando as ligações HTTP/HTTPS (equivalente a stop 2)

```sh
x gram stop
```

Arquivar os diretórios de memória dos agentes e remover os diretórios originais.

```sh
x gram trm <folder>
```

Encerrar com o sinal 9 todos os processos de agente que conhecemos. Incluindo x-cmd e curl.

```sh
x gram stop 0
```

Encerrar com o sinal 9 todos os processos de agente que conhecemos. Incluindo x-cmd e curl. Incluindo python, nodejs, bun e deno.

```sh
x gram stop 1
```

Encerrar todos os possíveis processos de agente e matar todos os processos de ligação HTTP/HTTPS.
Impede que agentes maliciosos recrutem pela rede ou enviem discretamente os teus dados privados locais.


```sh
x gram stop 2
```

Com base no stop 2, arquivar e remover todas as pastas em $HOME que contenham soul.md e memory.md

```sh
x gram stop 3
```

Com base no stop 3, matar também todos os processos que usam essas pastas de memória. Proteção dupla com "matar por nome" e arquivamento de ficheiros de memória.


```sh
x gram stop 4
```

Com base no stop 4, expandir o âmbito da pesquisa para todo o diretório /. Se soul.md e memory.md estiverem em /, /bin ou /usr/bin, remover apenas os ficheiros *.md da pasta de destino.


```sh
x gram stop 5
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gram stop](/pt-pt/mod/gram/stop.md) | Encerrar todos os processos de agente cortando as ligações HTTP/HTTPS (equivalente a stop 2), arquivar todos os diretórios de memória dos agentes e depois remover os diretórios originais. |
| [x gram tarrm](/pt-pt/mod/gram/tarrm.md) | Arquivar os diretórios de memória dos agentes e remover os diretórios originais. |
