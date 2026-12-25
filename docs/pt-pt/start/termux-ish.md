---
url: /pt-pt/start/termux-ish.md
---

# Instalar o x-cmd no Termux e no iSH

🎯 Este documento descreve como instalar o `x-cmd` nos ambientes Termux (Android) e iSH (iOS).

:::warning
O suporte do `x-cmd` ao Termux do Android e ao iSH do iOS ainda está em desenvolvimento.
:::

## Objetivos

Razões para começar este trabalho:

1. É desafiante
2. Alguns utilizadores já tentaram e deram feedback em issues relacionadas
3. Estes ambientes têm problemas de desempenho mais evidentes, o que ajuda a avaliar e a melhorar o desempenho de forma mais eficaz

Tal como nos sistemas BSD, a maioria das funções e dos programas de TUI escritos em Shell e AWK corre normalmente. Os problemas concentram-se sobretudo na compatibilidade de certos pacotes binários.

## iOS iSH

O iSH é um ambiente de shell Linux a correr no iOS, disponível para download na App Store.

Situação atual:
- A instalação de pacotes via `pkg` tem problemas
- Os problemas de desempenho são evidentes (mesmo num iPhone 14 Pro)

<div grid="~ cols-2 gap-4">
    <img src="/image/start/ish-xls.webp" alt="x ls" class="rd" grid="col-start-1 col-span-2" />
    <img src="/image/start/ish-xpath.webp" alt="x path" class="rd" />
    <img src="/image/start/ish-xps.webp" alt="x ps" class="rd" />
</div>

## Android Termux

O Termux é um ambiente de shell Linux a correr no Android, disponível para download na Google Play Store.

Vota na urgência da adaptação ao Termux: [Mais suporte no Termux?](https://github.com/x-cmd/x-cmd/discussions/218)
