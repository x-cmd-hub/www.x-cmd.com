---
url: /pt-br/start/faq.md
---

# Perguntas frequentes sobre o X-CMD

## Q0: Por que o [1min](/pt-br/1min/.md) usa Shell em vez de linguagens de alto nível

Já implementei soluções parecidas em TypeScript, Go, Rust e C antes de decidir explorar Shell e AWK. As principais considerações foram:

::::ul
:::li Disponibilidade universal
Shell e AWK existem na maioria dos sistemas de servidor, sem exigir runtime adicional no download
:::

:::li Forte capacidade de cola
O Shell tem excelente capacidade de interação com o sistema, adequado para encapsular e estender
:::

:::li Partida rápida
O tempo de partida do Shell é extremamente rápido, minimizando a sobrecarga introduzida pelo encapsulamento
:::
::::

Houve muitas considerações detalhadas ao longo dos últimos três anos. Por exemplo, POSIX Shell e AWK têm muitas limitações e questões de eficiência de execução; houve algumas compensações e desvios pelo caminho. Vou escrever sobre os detalhes da evolução técnica em um artigo separado mais adiante.

## Q1: Conflitos e sobreposições com softwares semelhantes

> **Pergunta original**: uso o .zshrc para configurar o tema ohmyzsh + starship, junto com alguns plugins e muitas configurações. O x-cmd vai ter prioridade sobre as minhas?

O x-cmd foi desenhado para evitar conflitos comuns de variáveis e funções sempre que possível.

Pegando o nvm como exemplo:
- Depois de instalar o nvm e depois o x-cmd, o nvm continua funcionando
- Se você também usar o x-cmd env para instalar o node, qual dos dois é usado depende da ordem de carregamento no bashrc/zshrc — **o que for carregado depois sobrepõe o que foi carregado antes**

Da mesma forma, se você usar temas do ohmyzsh e temas do x-cmd, o carregado depois sobrepõe o carregado antes. Desativar os temas do x-cmd em geral não afeta os temas do ohmyzsh. Se encontrar algum bug, por favor relate nas [GitHub Issues](https://github.com/x-cmd/x-cmd/issues).

## Q2: Impacto do x-cmd no ambiente

::::ul
:::li Filosofia de design
Leve, rápido, transparente e de baixa intrusão
:::

:::li Método de carregamento
Só acrescenta uma linha de código de carregamento ao bashrc/zshrc, com comentários especiais do x-cmd, que pode ser comentada manualmente a qualquer momento se você não quiser carregá-lo
:::

:::li Local de armazenamento
Todos os caches, pacotes e diretórios de instalação ficam em `$HOME/.x-cmd.root`
:::
::::

Imagino o x-cmd como uma AK47: design simples, alta confiabilidade, poder de fogo potente, **capaz de operar em ambientes hostis** (funciona no ash do alpine, no dash do debian, com experiência de uso consistente).

**A diferença é que o x-cmd também tem capacidades de invocação**: o pkg introduz softwares binários e outros ecossistemas de linguagens de script, e o webclient baseado em curl chama facilmente serviços de nuvem/IA.

## Q3: Impacto do x-cmd na velocidade de partida do shell

**O x-cmd fez otimizações consideráveis na partida**:

::::ul
:::li Tempo de carregamento
Pegando o MacBook M1 como exemplo:
- o carregamento do bash leva cerca de 50ms
- o carregamento do zsh leva cerca de 120ms (metade disso vai para o carregamento do bash-completion/zsh-completion)
:::

:::li Otimização futura
Esses dois frameworks serão completamente substituídos pelo framework advise do x-cmd, com uma meta de design de menos de 50ms
:::

:::li Performance extrema
Quando o x-cmd é introduzido como biblioteca de shell, o carregamento leva cerca de 13ms no MacBook M1. O plano é gastar mais 10ms carregando o advise, completando o carregamento dentro de 25ms
:::
::::

Já faz mais do que muitos frameworks (asdf/nvm/pyenv + oh-my-zsh), e com menos tempo de carregamento.

## Q4: O x-cmd pode ser customizado e estendido

Sim, e esse é o objetivo mais importante.

### Para usuários de Shell

1. Basta definir uma função `___x_cmd_<name>` e você pode usá-la via `x <name>`
2. Há muitas áreas para explorar mais adiante: completamentos rápidos personalizados (envolve o refinamento do módulo advise), prompts de IA (padronização de interface), geração de ajuda
3. Especificações melhores serão fornecidas mais adiante

### Para usuários de Python/Node/Perl/Ruby

1. Como um time de desenvolvimento profissional em POSIX Shell, não recomendamos usar POSIX Shell para desenvolvimento — há questões de compatibilidade demais para levar em conta
2. Na maior parte do tempo, use python/node/perl/ruby para desenvolver; essas linguagens são padronizadas e contam com ferramentas universais de gerenciamento de pacotes. Os problemas de deploy são resolvidos pelo pkg e pelo mod do x-cmd
3. Depois de escrever o script, em qualquer ambiente com o x-cmd instalado, basta rodar `x <script path>` e o x-cmd resolve as dependências e executa

## Q5: Sincronização e exportação de configuração

> **Pergunta original**: para os módulos theme e env, existe alguma funcionalidade de sincronização/migração/exportação de configuração? Configuração multiplataforma

O módulo hub e o serviço hub serão lançados em breve para resolver esse problema, cuidando do upload e do download dos arquivos de configuração. A abordagem cautelosa não decorre de questões de implementação de recursos, e sim da necessidade de uma consideração cuidadosa com a privacidade e a proteção por criptografia/segurança dos dados importantes.

Sentindo o peso das expectativas, mas é preciso tempo para avançar com cuidado, sem querer introduzir questões de compatibilidade ao acrescentar recursos.

## Q6: [pkg](/pt-br/pkg/.md), [mod](/pt-br/mod/.md) e aprimoramento de funcionalidades

> **Pergunta original**: os aplicativos de ferramentas foram aprimorados, mas os usuários que querem algo pronto para usar ou com menos configuração tendem a preferir devutils ou aplicativos mais visuais?

::::ul
:::li Coexistência
O x-cmd não exclui nenhuma ferramenta existente e busca uma convivência harmoniosa com elas, mesmo quando a funcionalidade se sobrepõe
:::

:::li Cenários gerais
As metas de design visam a cenários gerais, usáveis tanto em ambientes de desenvolvimento local quanto por engenheiros de operações em servidores desconhecidos — intrusão extremamente baixa
:::

:::li Design de UI
Busca componentes simples mas eficientes, oferecendo soluções em domínios diferentes com os mesmos padrões de interação. As operações, a nomenclatura e as interações de gh, gt e gl são mantidas o mais consistentes possível
:::

:::li Foco em usuários profissionais
O design visa, em última instância, a usuários profissionais. Usuários de primeiro nível são um estado passageiro; quem usa com frequência inevitavelmente se torna profissional. Muitas considerações foram feitas para aumentar a amigabilidade de quem está começando, com muitos comandos funcionando de saída
:::

:::li Navalha de Occam
Não multiplicar entidades além do necessário. Não vamos introduzir conceitos transicionais apenas para baixar a curva de aprendizado; esses conceitos redundantes aumentam a complexidade quando os usuários chegam ao nível profissional. Deixar que os usuários comecem mais rápido por meio de demonstrações, tldr, exemplos específicos e cenários
:::
::::

O surgimento da IA me convence de que manter a precisão profissional e a simplicidade é o caminho certo — a própria IA pode fornecer aos usuários uma orientação suficiente.

## Q7: [Requisitos de configuração dos atalhos](/pt-br/mod/.md)

1. Os usuários podem escolher disparar a instalação do fzf pelo x-cmd com `x fzf`, ou instalar o fzf pelo próprio método e usá-lo como recomendado no site oficial
2. O objetivo do x-cmd é oferecer aos usuários mais possibilidades convenientes, minimizando os outros custos dessas possibilidades
