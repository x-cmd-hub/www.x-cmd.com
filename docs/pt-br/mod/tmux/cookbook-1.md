---
url: /pt-br/mod/tmux/cookbook-1.md
---

# Tmux é difícil de configurar ou de usar? O `x tmux` reduz o custo de começar e de usar no dia a dia

![x tmux](/pt-br/image/mod/tmux.1_1.webp)

As pessoas defendem o tmux por causa das sessões remotas persistentes e das várias divisões de tela em uma só tela — parece ótimo. Quando você realmente tenta, a história muda: qual é o prefixo, como sessões e janelas se aninham, por onde começar com o `.tmux.conf`. Documentações e posts se acumulam, **mas os comandos principais ficam espalhados** — e o entusiasmo costuma esfriar antes de você ir longe.

O objetivo do módulo `tmux` é simples: **tirar a barreira de uso do tmux** — você não deveria precisar se tornar um "especialista em configuração" antes que ele pareça utilizável. O Tmux vale a pena manter a longo prazo; o caminho de entrada não deveria ser "termine primeiro meia página de configuração".

**O `x tmux` prepara primeiro a camada de que você precisa para o dia a dia**: cor, mouse, rolagem, um menu de clique direito, cópia, linha de status — as peças pequenas, mas necessárias — para você ter uma base de onde partir e poder aprofundar quando quiser. Ele não substitui o tmux; é um jeito mais rápido de fazer o tmux funcionar para tarefas de verdade.

## Começando

::::ol
:::li Inicializar a configuração
Em um terminal, rode **`x tmux --setup`** e depois reinicie o tmux ou abra uma nova sessão para que a configuração entre em vigor.
:::

:::li Conectar ou criar uma sessão rapidamente
Rode **`x tmux :session-name`** (por exemplo **`x tmux :asd`**).
:::

:::li O dia a dia dentro do tmux
Use o mouse para trocar de divisão e arrastar splits; para abrir o **menu popup**, pressione <kbd>Control</kbd> + <kbd>b</kbd> (prefixo), **depois** pressione <kbd>b</kbd>
:::

:::li Ajuda e subcomandos
Rode **`x tmux --help`**, ou leia a documentação dos módulos do x-cmd e combine as flags nativas do tmux conforme a necessidade.
:::
::::

::: tip
Para um teste rápido na prática: rode **`x tmux --setup`** e depois **`x tmux :any-session-name-you-like`**. Dentro do tmux, pressione <kbd>Control</kbd> + <kbd>b</kbd>, **depois** <kbd>b</kbd> para abrir o **menu popup**.
:::

## O que este módulo resolve

::::ul
:::li Configuração trabalhosa? Um comando basta
```sh
x tmux --setup
```

**Montar a sua configuração ou emendar trechos de `.tmux.conf`** — **pule uma peça e a experiência costuma escorregar**; o que realmente pesa no dia a dia costuma ser estas necessidades de interação:

1. **Exibição**: se a cor verdadeira e os temas combinam com o seu terminal, como a linha de status fica legível — senão a sessão parece acinzentada e difícil de ler.
2. **Mouse e rolagem**: clicar nas divisões, arrastar splits, se a roda do mouse funciona bem — sem isso, você fica decorando teclas.
3. **Cópia e a área de transferência do sistema**: se as seleções chegam à área de transferência e funcionam com o colar do terminal.
4. **Menu de clique direito**: as ações comuns do menu — splits, novas janelas, árvore de sessões, abrir ou fechar janela ou sessão; **trocar de máquina, terminal ou versão do tmux e você muitas vezes precisa descobrir tudo isso de novo**.

**O `x tmux --setup` aplica um padrão curado**: o x-cmd mantém essa configuração dentro do repositório e a conecta ao `~/.tmux.conf` (criando o arquivo se ele não existir). As áreas acima são cobertas com padrões voltados ao uso típico; reinicie ou abra uma nova sessão do tmux e você passa a rodar com essa stack. Para ajustes pessoais, acrescente ou sobrescreva trechos no `~/.tmux.conf`.
:::

:::li Comandos e teclas difíceis de lembrar? Comece com esta combinação

Pressione <kbd>Control</kbd> + <kbd>b</kbd> (prefixo), **depois** <kbd>b</kbd>


Isso abre o **menu popup** — splits, novas janelas, árvore de sessões e outras ações comuns estão lá; você não precisa da tabela completa de atalhos no primeiro dia.
![x tmux popup](/pt-br/image/mod/tmux.1_2.webp)
:::

:::li Esquece sempre como entrar em uma sessão? Lembre só de `x tmux :<session-name>`
Antes você tinha que se bifurcar conforme a sessão já existisse:
1. **Sem sessão** → **`tmux new -s session-name`** (ou `new-session`)
2. **Sessão existe** → **`tmux attach -t session-name`**
3. Muitas vezes **`tmux ls`** no meio do caminho para ver o que está rodando

Agora, **`x tmux :<session-name>`**, por exemplo:

```sh
# Conectar-se a asd; criar uma sessão chamada asd se ela não existir
x tmux :asd
```
![x tmux quick_session](/pt-br/image/mod/tmux.1_3.webp)
:::

:::li Como instalar o tmux? Deixe com o `x tmux`
O `x tmux` detecta se o tmux está instalado e **baixa-o sob demanda** quando falta, e depois inicia como sempre
:::
::::

## Perguntas frequentes

:::details Qual a diferença entre o x tmux e instalar apenas o tmux? {open}
1. A **camada de início fácil** serve para você **chegar a um tmux que dá para usar rápido**: já de fábrica ela conecta mouse, **menu popup**, área de transferência e rolagem, linha de status — a **interação básica** funciona conectada desde a primeira sessão.
2. Atalhos de sessão, aliases e menus reduzem o que você precisa lembrar. **O que na verdade roda ainda é o comando `tmux` do sistema** — a sintaxe e os subcomandos oficiais (como `attach` e `ls`) continuam funcionando; você não fica preso a uma gramática paralela.
:::

:::details Já tem o seu próprio `.tmux.conf`? {open}
Trate o que o x-cmd fornece como uma **base**: no seu próprio arquivo, sobrescreva ou acrescente como quiser; continua compatível com o tmux original. Para remover a integração do x-cmd:

```sh
x tmux --clear
```

:::

:::details Cópia, mouse ou rolagem não batem com a documentação? {open}
O comportamento da área de transferência, da roda do mouse e do botão direito depende da **versão do tmux, do terminal e do sistema operacional** — o seu ambiente local manda; o setup cobre os casos comuns, mas ainda pode ser preciso um pequeno ajuste local.
:::

:::details Como adiciono símbolos ou setas à barra de status? {open}
1. O módulo **`x font`** é recomendado para instalar as [Nerd Fonts](https://www.nerdfonts.com/) e configurar o terminal para usar uma dessas fontes; mais detalhes → [módulo font](/pt-br/mod/font.md)
2. No `~/.tmux.conf`, adicione o seguinte <mark>acima</mark> da linha `# boot up x-cmd` (salve e depois reinicie ou recarregue o tmux para que entre em vigor):

```txt{1-10}
___X_CMD_TMUX_RIGHT_ARROW_ICON=''
___X_CMD_TMUX_LEFT_ARROW_ICON=''
___X_CMD_TMUX_RIGHT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_LEFT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_SESSION_ICON='  '
___X_CMD_TMUX_UPLOAD_SPEED_ICON=''
___X_CMD_TMUX_DOWNLOAD_SPEED_ICON=''
___X_CMD_TMUX_TIME_ICON='  '
___X_CMD_TMUX_FOLDER_ICON=''
___X_CMD_TMUX_USER_ICON=' '

source-file '/.../x-cmd.tmux.conf' # boot up x-cmd
```
:::
