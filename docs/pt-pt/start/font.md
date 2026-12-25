---
url: /pt-pt/start/font.md
---

# Como instalar fontes em diferentes plataformas

Muitas ferramentas de terminal modernas e soluções de embelezamento de UI dependem de pacotes de fontes adicionais para exibir corretamente ícones, símbolos ou caracteres decorativos. Os casos de uso mais comuns incluem:

- **Listagem de ficheiros melhorada**: ferramentas como o `lsd` melhoram a legibilidade com ícones do tipo de ficheiro
- **Prompts de terminal embelezados**: ferramentas como [starship](/pt-pt/mod/starship.md), [ohmyposh](/pt-pt/mod/ohmyposh.md) e [x theme](/pt-pt/mod/theme.md) dependem de fontes para exibir o estado do Git, pequenos ícones e outras informações decorativas

Essas ferramentas normalmente usam fontes patcheadas do projeto [Nerd Fonts](https://www.nerdfonts.com/). As Nerd Fonts incluem versões patcheadas de fontes populares (como FiraCode, Hack, JetBrains Mono etc.) que integram os símbolos do Powerline e milhares de ícones.

::::ol
:::li Descarregar e instalar fontes
Usa o módulo `x font` para encontrar e descarregar fontes:

```bash
# Ativa a TUI interativa do fzf para selecionar e descarregar fontes
x font i

# Descarrega uma fonte específica diretamente
x font install nerd/FiraCode
```

> Para mais detalhes sobre o módulo `x font`, vê a [documentação dedicada](/pt-pt/mod/font/cookbook-1.md).
:::

:::li Configurar a fonte do terminal
Depois de instalar as fontes no sistema, precisas de configurar manualmente o emulador de terminal para as usar.

**Windows Terminal**
1. Abre as Configurações do Terminal --> Seleciona "Defaults" --> Clica em "Appearance" --> Escolhe a fonte que preferes no campo Font face --> Clica em "Save"
   ![terminal_font.win](/pt-pt/image/start/terminal_font.win.1.webp)
2. Como alternativa, abre o `settings.json` do terminal e define `font.face` com o nome da fonte desejada:
   ```json
   "profiles": {
      "defaults": {
         "font": {
            "face": "FiraCode Nerd Font Mono"
         }
      }
   }
   ```

Depois da configuração, reinicia o terminal para garantir que a fonte entre em vigor.

**Terminal do macOS**
1. Abre as Configurações do Terminal --> Seleciona "Profile" --> Clica em "Change" font --> Escolhe a fonte que preferes no campo Font
   ![terminal_font.darwin](/pt-pt/image/start/terminal_font.darwin.1.webp)

Depois da configuração, reinicia o terminal para garantir que a fonte entre em vigor.

Se os ícones ainda não aparecerem corretamente, verifica se o nome da fonte está corretamente definido no terminal, ou tenta trocar por outra variante de Nerd Font.
:::
::::

## Perguntas frequentes

:::details Como configurar as fontes em outros emuladores de terminal e editores de código? {open}

Para saber configurar mais emuladores de terminal e editores de código, vê a [documentação dedicada](/pt-pt/mod/font/cookbook-2.md).
:::
