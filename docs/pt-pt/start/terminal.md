---
url: /pt-pt/start/terminal.md
---

# Terminais compatíveis

O x-cmd é desenhado para ambientes de linha de comandos multiplataforma. Os seus recursos centrais funcionam de forma independente de componentes gráficos ou de capacidades específicas do terminal. Enquanto o emulador de terminal suportar o padrão VT100, podes usar os comandos principais do x-cmd sem configuração adicional.

::::ul
:::li Sem dependências para os recursos básicos
Quer uses o Terminal.app nativo do macOS, o tty do Linux ou o Windows PowerShell, o x-cmd executa os teus comandos básicos em todos esses ambientes.
:::

:::li Suporte a ícones e caracteres
Certos módulos ou ferramentas de terceiros integradas (como `x theme`, `lsd`, `starship` etc.) usam ícones para melhorar a experiência do utilizador e dependem de fontes especiais como as [Nerd Fonts](/pt-pt/start/font.md). Se o terminal não for configurado corretamente, os ícones podem aparecer como caracteres embaralhados ou pontos de interrogação.

Recomendamos instalar e ativar fontes com extensões de ícones ([configuração de fontes](/pt-pt/start/font.md)), especialmente para as seguintes ferramentas:
- **Ferramentas de listagem de ficheiros**: como o [lsd](/pt-pt/pkg/lsd.md), que usa ícones para distinguir diretórios, ficheiros e links simbólicos
- **Temas de prompt do terminal**: como [x theme](/pt-pt/mod/theme.md), [starship](/pt-pt/mod/starship.md), [ohmyposh](/pt-pt/mod/ohmyposh.md)
:::

:::li Suporte à exibição de imagens
O x-cmd é compatível com ferramentas que conseguem pré-visualizar imagens diretamente no terminal (como o [yazi](/pt-pt/pkg/yazi.md)). Essas ferramentas dependem do suporte do terminal ao **protocolo de gráficos Sixel** ou a extensões gráficas semelhantes.

Nem todos os terminais têm suporte a Sixel hoje. Recomendamos usar um terminal com capacidade de exibição de imagens para ativar esses recursos avançados.
:::
::::

## Terminais de terceiros

Aqui estão alguns emuladores de terminal de terceiros populares que testámos:

| Terminal  | Plataforma             | Suporte a imagens Sixel | Observações                                  |
|-----------|----------------------|---------------------|----------------------------------------|
| Alacritty | Linux, macOS, Windows| ❓ Desconhecido          | Rápido e leve, mas sem exibição de imagens |
| Ghostty   | Linux, macOS, Windows| ❓ Desconhecido          | Design moderno, ainda em desenvolvimento    |
| Tabby     | Linux, macOS, Windows| ✅ Compatível        | Multiplataforma e visualmente atraente, com pré-visualização de imagens |
| Terminus  | Linux, macOS, Windows| ❓ Desconhecido          | Baseado em Electron, interface amigável |
| Kitty     | Linux, macOS         | ⚠️ Não é Sixel, mas tem suporte a imagens | Usa protocolo de imagens próprio, não é compatível com Sixel |

Os terminais nativos do sistema (como o Terminal.app do macOS ou os terminais por omissão das distribuições Linux) normalmente priorizam a estabilidade e podem não ter recursos avançados como exibição gráfica. Por isso, muitos utilizadores escolhem terminais de terceiros mais ricos em recursos.

Acolhemos todas as ótimas soluções de terminal, sejam open source, comerciais ou proprietárias. Se tiveres recomendações para partilhar, fica à vontade para as partilhar na [GitHub Discussion #224](https://github.com/x-cmd/x-cmd/discussions/224).

## Perguntas frequentes

:::details O que os utilizadores de Windows devem fazer ao encontrar problemas de compatibilidade de exibição? {open}

O Windows Terminal pode ter problemas de compatibilidade de exibição em certos cenários (por exemplo, ao usar ferramentas como `tmux` ou `fzf` num ambiente `git-bash`). Se encontrares esses problemas, considera usar os terminais de terceiros recomendados nesta página que têm suporte ao Windows para contornar o problema.
:::

Ao escolher um terminal, considera equilibrar os requisitos funcionais com as preferências pessoais. O x-cmd compromete-se a oferecer ampla compatibilidade e a adaptar-se continuamente às tendências dos terminais principais.
