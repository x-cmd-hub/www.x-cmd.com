---
url: /pt-br/start/shell.md
---

# Modos de runtime do X-CMD em shells POSIX e não-POSIX

🎯 Este documento descreve como o x-cmd roda em shells como `dash`, `bash`, `zsh`, `fish`, `nushell` e `elvish`.

## POSIX Shell

O x-cmd usa sintaxe de shell compatível com POSIX para rodar na maioria dos sistemas da forma mais leve e eficiente possível.

:::tip Sobre o padrão POSIX
Este documento usa a distinção entre POSIX Shell e shell não-POSIX como uma explicação fácil de entender para os usuários, sem se aprofundar nas especificações do padrão POSIX.
:::

Durante o desenvolvimento, o x-cmd busca aproveitar os pontos em comum das implementações principais de POSIX Shell. Por exemplo, a palavra-chave `local`, embora não faça parte do padrão POSIX, é suportada pela maioria dos POSIX Shells, exceto pelo `KSH AJM 93` (uma variante do ksh). Por isso, para melhorar a capacidade de engenharia e a eficiência de runtime, o x-cmd usa `local` amplamente e abandona a possibilidade de rodar como biblioteca no KSH AJM 93.

## Dois modos de runtime

::::ul
:::li Modo de função de biblioteca
Roda o x-cmd diretamente como funções no shell.

**Vantagens:**
- **Baixo custo de partida**: o código do x-cmd é executado direto no processo do shell atual, sem criar processos adicionais
- **Compartilhamento de estado conveniente**: as mudanças feitas pelos módulos de aplicação do x-cmd podem ser passadas direto por variáveis de shell, sem comunicação entre processos
:::

:::li Modo de comando externo
Inicia um `POSIX Shell` como runtime para usar o x-cmd.

Para shells `não-POSIX`, como eles não conseguem rodar o código do x-cmd diretamente, o shell do sistema é usado para chamar o x-cmd como comando externo.

**Experiência prática:**
- O shell do sistema (/bin/sh) inicia e roda muito rápido. O x-cmd é organizado com carregamento sob demanda rigoroso, o que resulta em latência mínima
- A maioria dos casos de uso do x-cmd são aplicações TUI (como `x ollama`, `x gh`, `x ls`), que funcionam por completo no modo comando externo
- Comparado à latência de rede, o custo de partida de processos é desprezível
:::
::::

## POSIX Shell -- modo de função de biblioteca por padrão

No bash, dash, ash e zsh, o x-cmd roda no **modo de função de biblioteca** por padrão.

::::ul
:::li Bash
O `Bash` é o `POSIX Shell` mais comum, amplamente usado em ambientes Linux e Unix-like.

**Bash 4/5**
- As distribuições Linux principais e o WSL vêm com Bash 4 ou Bash 5 por padrão
- O `Git for Windows` usa Bash 5 por padrão desde 2023
- O Bash no ecossistema `cosmo` também é Bash 5

**Bash 3**
- O `/bin/sh` padrão do MacOS ainda é baseado no Bash 3. Por causa das restrições de licença GPLv3, é improvável que seja atualizado em breve
- O x-cmd fez as devidas gambiarras e adaptações no código
:::

:::li Zsh
Tanto o MacOS quanto o Kali Linux trazem o `zsh` como shell de login padrão, com capacidades interativas poderosas e recursos de extensão ricos.

O zsh se comporta de forma diferente do bash, ash e dash em vários pontos. O x-cmd se adapta a essas diferenças aproveitando os pontos fortes e evitando as fraquezas.
:::

:::li Dash
O Debian e suas distribuições derivadas (Ubuntu, Kali, Manjaro etc.) usam o `dash` como `/bin/sh` por padrão. O dash é um shell leve típico, que roda extremamente rápido, mas não tem alguns recursos avançados.
:::

:::li Ash
O shell padrão do `BusyBox` e do `Alpine`, amplamente usado em Docker e distribuições Linux leves. É o shell preferido para sistemas Linux mínimos.
:::
::::

## Shell não-POSIX -- modo de comando externo por padrão

O x-cmd suporta os seguintes shells no **modo de comando externo**, com ajustes feitos para as características de design de cada shell:

::::ul
:::li [nushell](/pt-br/start/nushell.md)
Usa um design de pipeline orientado a dados, com capacidades de processamento de dados excelentes que se alinham bem à filosofia de fluxo de dados do x-cmd.
:::
:::li [elvish](/pt-br/start/elvish.md)
Um shell funcional com sintaxe no estilo `Lisp`, único e inovador.
:::
:::li [xonsh](/pt-br/start/xonsh.md)
Um shell que combina a sintaxe do Python, oferecendo tanto recursos de shell quanto execução direta de código Python.
:::
:::li [fish](/pt-br/start/fish.md)
Excelentes escolhas de design, com completamentos ricos e experiência interativa eficiente por padrão.
:::
:::li [tcsh](/pt-br/start/tcsh.md)
O shell de login padrão do FreeBSD, com processamento de fluxo de dados baseado em palavras.
:::
:::li [powershell](/pt-br/start/powershell.md)
O shell pré-instalado do Windows, com suporte a passagem de objetos por pipeline. Saiba mais sobre [módulos](/pt-br/mod/.md)
:::
::::

## Perguntas frequentes

:::details Status de suporte ao Ksh {open}
O x-cmd hoje tem suporte limitado ao Ksh (KornShell), especialmente ao PD Ksh (shell padrão do OpenBSD).

- Como o Ksh 93 não tem suporte à palavra-chave `local`, os problemas de compatibilidade afetam bastante o código, então não é uma prioridade de suporte no curto prazo
- O KSH AJM 93u tem problemas de escopo de variáveis de função, o que torna o suporte no modo biblioteca improvável, embora a compatibilidade no modo comando externo seja possível
- O OpenBSD ainda não foi testado por completo, e o sistema PKG não foi portado para o OpenBSD nem para o FreeBSD, então a adaptação ao PD Ksh não está priorizada no momento

Se você tiver requisitos, [envie uma issue ou um e-mail de feedback](/pt-br/start/community.md).
:::
