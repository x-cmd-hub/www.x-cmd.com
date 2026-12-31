---
url: /pt-br/start/terminal.md
---

# Terminais suportados

O x-cmd é desenhado para ambientes de linha de comando multiplataforma. Seus recursos centrais funcionam de forma independente de componentes gráficos ou capacidades específicas do terminal. Enquanto o emulador de terminal suportar o padrão VT100, você pode usar os comandos principais do x-cmd sem configuração adicional.

::::ul
:::li Sem dependências para os recursos básicos
Seja usando o Terminal.app nativo do macOS, o tty do Linux ou o Windows PowerShell, o x-cmd roda seus comandos básicos em todos esses ambientes.
:::

:::li Suporte a ícones e caracteres
Certos módulos ou ferramentas de terceiros integradas (como `x theme`, `lsd`, `starship` etc.) usam ícones para aprimorar a experiência do usuário e dependem de fontes especiais como as [Nerd Fonts](/pt-br/start/font.md). Se o terminal não for configurado corretamente, os ícones podem aparecer como caracteres embaralhados ou interrogações.

Recomendamos instalar e habilitar fontes com extensões de ícones ([configuração de fontes](/pt-br/start/font.md)), especialmente para as seguintes ferramentas:
- **Ferramentas de listagem de arquivos**: como o [lsd](/pt-br/pkg/lsd.md), que usa ícones para distinguir diretórios, arquivos e links simbólicos
- **Temas de prompt do terminal**: como [x theme](/pt-br/mod/theme.md), [starship](/pt-br/mod/starship.md), [ohmyposh](/pt-br/mod/ohmyposh.md)
:::

:::li Suporte a exibição de imagens
O x-cmd é compatível com ferramentas que conseguem pré-visualizar imagens direto no terminal (como o [yazi](/pt-br/pkg/yazi.md)). Essas ferramentas dependem do suporte do terminal ao **protocolo de gráficos Sixel** ou a extensões gráficas similares.

Nem todos os terminais suportam Sixel hoje. Recomendamos usar um terminal com capacidade de exibição de imagens para habilitar esses recursos avançados.
:::
::::

## Terminais de terceiros

Aqui estão alguns emuladores de terminal de terceiros populares que testamos:

| Terminal  | Plataforma             | Suporte a imagens Sixel | Observações                                  |
|-----------|----------------------|---------------------|----------------------------------------|
| Alacritty | Linux, macOS, Windows| ❓ Desconhecido          | Rápido e leve, mas sem exibição de imagens |
| Ghostty   | Linux, macOS, Windows| ❓ Desconhecido          | Design moderno, ainda em desenvolvimento    |
| Tabby     | Linux, macOS, Windows| ✅ Suportado        | Multiplataforma e visualmente atraente, com pré-visualização de imagens |
| Terminus  | Linux, macOS, Windows| ❓ Desconhecido          | Baseado em Electron, interface amigável |
| Kitty     | Linux, macOS         | ⚠️ Não é Sixel, mas suporta imagens | Usa protocolo de imagens próprio, não é compatível com Sixel |

Os terminais nativos do sistema (como o Terminal.app do macOS ou os padrões das distribuições Linux) normalmente priorizam a estabilidade e podem não ter recursos avançados como exibição gráfica. Por isso, muitos usuários escolhem terminais de terceiros mais ricos em recursos.

Acolhemos todas as ótimas soluções de terminal, sejam open source, comerciais ou proprietárias. Se você tiver recomendações para compartilhar, fique à vontade para postá-las na [GitHub Discussion #224](https://github.com/x-cmd/x-cmd/discussions/224).

## Perguntas frequentes

:::details O que os usuários de Windows devem fazer ao encontrar problemas de compatibilidade de exibição? {open}

O Windows Terminal pode ter problemas de compatibilidade de exibição em certos cenários (por exemplo, ao usar ferramentas como `tmux` ou `fzf` em um ambiente `git-bash`). Se você encontrar esses problemas, considere usar os terminais de terceiros recomendados nesta página que suportam o Windows para contornar a questão.
:::

Ao escolher um terminal, considere equilibrar os requisitos funcionais com as preferências pessoais. O x-cmd se compromete a oferecer ampla compatibilidade e a se adaptar continuamente às tendências dos terminais principais.
