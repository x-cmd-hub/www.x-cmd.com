---
url: /pt-pt/start/faq.md
---

# Perguntas frequentes sobre o X-CMD

## Q0: Por que o [1min](/pt-pt/1min/.md) usa Shell em vez de linguagens de alto nível

Já implementei soluções parecidas em TypeScript, Go, Rust e C antes de decidir explorar Shell e AWK. As principais considerações foram:

::::ul
:::li Disponibilidade universal
Shell e AWK existem na maioria dos sistemas de servidor, sem exigir runtimes adicionais durante a instalação
:::

:::li Forte capacidade de integração
O Shell tem uma excelente capacidade de interação com o sistema, o que o torna adequado para encapsular e estender
:::

:::li Arranque rápido
O tempo de arranque do Shell é extremamente rápido, minimizando a sobrecarga introduzida pelo encapsulamento
:::
::::

Houve muitas considerações detalhadas ao longo dos últimos três anos. Por exemplo, POSIX Shell e AWK têm muitas limitações e problemas de eficiência de execução; houve algumas compensações e alguns desvios pelo caminho. Vou escrever sobre os detalhes da evolução técnica num artigo separado, mais adiante.

## Q1: Conflitos e sobreposições com software semelhante

> **Pergunta original**: Uso o .zshrc para configurar o tema ohmyzsh + starship, junto com alguns plugins e muitas configurações. O x-cmd vai ter prioridade sobre as minhas?

O x-cmd foi desenhado para evitar conflitos comuns de variáveis e funções sempre que possível.

Tomando o nvm como exemplo:
- Depois de instalar o nvm e depois o x-cmd, o nvm continua a funcionar
- Se também usares o x-cmd env para instalar o node, qual dos dois é usado depende da ordem de carregamento no bashrc/zshrc — **o que for carregado depois sobrepõe o que foi carregado antes**

Da mesma forma, se usares temas do ohmyzsh e temas do x-cmd, o carregado depois sobrepõe o carregado antes. Desativar os temas do x-cmd em geral não afeta os temas do ohmyzsh. Se encontrares algum bug, por favor reporta-o nas [GitHub Issues](https://github.com/x-cmd/x-cmd/issues).

## Q2: Impacto do x-cmd no ambiente

::::ul
:::li Filosofia de design
Leve, rápido, transparente e de baixa intrusão
:::

:::li Método de carregamento
Só acrescenta uma linha de código de carregamento ao bashrc/zshrc, com comentários especiais do x-cmd, que podes comentar manualmente a qualquer momento, se não quiseres carregá-lo
:::

:::li Local de armazenamento
Todas as caches, pacotes e diretórios de instalação ficam em `$HOME/.x-cmd.root`
:::
::::

Imagino o x-cmd como uma AK47: design simples, alta fiabilidade, poder de fogo potente, **capaz de operar em ambientes hostis** (funciona no ash do Alpine, no dash do Debian, com experiência de uso consistente).

**A diferença é que o x-cmd também tem capacidades de invocação**: o pkg disponibiliza software binário e outros ecossistemas de linguagens de script, e o cliente web baseado em curl chama facilmente serviços de nuvem/IA.

## Q3: Impacto do x-cmd na velocidade de arranque do shell

**O x-cmd fez otimizações consideráveis no arranque**:

::::ul
:::li Tempo de carregamento
Tomando o MacBook M1 como exemplo:
- o carregamento do bash leva cerca de 50ms
- o carregamento do zsh leva cerca de 120ms (metade disso vai para o carregamento do bash-completion/zsh-completion)
:::

:::li Otimização futura
Esses dois frameworks serão completamente substituídos pelo framework advise do x-cmd, com um objetivo de design inferior a 50ms
:::

:::li Desempenho extremo
Quando o x-cmd é carregado como biblioteca de shell, o carregamento leva cerca de 13ms no MacBook M1. O plano é gastar mais 10ms carregando o advise, completando o carregamento dentro de 25ms
:::
::::

Já faz mais do que muitos frameworks (asdf/nvm/pyenv + oh-my-zsh), e com menos tempo de carregamento.

## Q4: O x-cmd pode ser personalizado e estendido

Sim, e esse é o objetivo mais importante.

### Para utilizadores de Shell

1. Basta definir uma função `___x_cmd_<name>` e podes usá-la via `x <name>`
2. Há muitas áreas para explorar mais adiante: conclusões rápidas personalizadas (envolve o refinamento do módulo advise), prompts de IA (padronização de interface), geração de ajuda
3. Mais adiante, serão fornecidas especificações melhores

### Para utilizadores de Python/Node/Perl/Ruby

1. Como uma equipa de desenvolvimento profissional em POSIX Shell, não recomendamos usar POSIX Shell para desenvolvimento — há demasiadas questões de compatibilidade a ter em conta
2. Na maior parte do tempo, usa python/node/perl/ruby para desenvolver; essas linguagens são padronizadas e contam com ferramentas universais de gestão de pacotes. Os problemas de deploy são resolvidos pelo pkg e pelo mod do x-cmd
3. Depois de escrever o script, em qualquer ambiente com o x-cmd instalado, basta executar `x <script path>` e o x-cmd resolve as dependências e executa

## Q5: Sincronização e exportação de configuração

> **Pergunta original**: Para os módulos theme e env, existe alguma funcionalidade de sincronização/migração/exportação de configuração? Configuração multiplataforma

O módulo hub e o serviço hub serão lançados em breve para resolver esse problema, cuidando do upload e do download dos ficheiros de configuração. A abordagem cautelosa não decorre de questões de implementação de recursos, e sim da necessidade de ter em conta a privacidade e a proteção dos dados importantes por meio de criptografia e de medidas de segurança.

O peso das expectativas é grande, mas é preciso tempo para avançar com cuidado, sem querer introduzir questões de compatibilidade ao acrescentar recursos.

## Q6: [pkg](/pt-pt/pkg/.md), [mod](/pt-pt/mod/.md) e melhoria de funcionalidades

> **Pergunta original**: as ferramentas de linha de comandos foram melhoradas, mas os utilizadores que querem algo pronto a usar ou com menos configuração tendem a preferir devutils ou aplicações mais visuais?

::::ul
:::li Coexistência
O x-cmd não exclui nenhuma ferramenta existente e procura uma coexistência harmoniosa com elas, mesmo quando a funcionalidade se sobrepõe
:::

:::li Cenários gerais
Os objetivos de design visam cenários gerais, usáveis tanto em ambientes de desenvolvimento local quanto por engenheiros de operações em servidores desconhecidos — intrusão extremamente baixa
:::

:::li Design de UI
Procura componentes simples mas eficientes, oferecendo soluções em domínios diferentes com os mesmos padrões de interação. As operações, a nomenclatura e as interações de gh, gt e gl são mantidas o mais consistentes possível
:::

:::li Foco em utilizadores profissionais
O design visa, em última instância, utilizadores profissionais. Os utilizadores de primeiro nível são um estado passageiro; quem usa com frequência torna-se inevitavelmente profissional. Muitas considerações foram feitas para aumentar a facilidade de uso de quem está a começar, com muitos comandos a funcionar sem configuração prévia
:::

:::li Navalha de Occam
Não multiplicar entidades além do necessário. Não vamos introduzir conceitos transicionais apenas para reduzir a curva de aprendizagem; esses conceitos redundantes aumentam a complexidade quando os utilizadores chegam ao nível profissional. Deixar que os utilizadores comecem mais rápido por meio de demonstrações, tldr, exemplos específicos e cenários
:::
::::

O surgimento da IA convence-me de que manter a precisão profissional e a simplicidade é o caminho certo — a própria IA pode fornecer aos utilizadores uma orientação suficiente.

## Q7: [Requisitos de configuração dos atalhos](/pt-pt/mod/.md)

1. Os utilizadores podem escolher pedir ao x-cmd que instale o fzf com `x fzf`, ou instalar o fzf pelo próprio método e usá-lo como recomendado no site oficial
2. O objetivo do x-cmd é oferecer aos utilizadores mais possibilidades convenientes, minimizando os outros custos dessas possibilidades
