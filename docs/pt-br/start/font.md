---
url: /pt-br/start/font.md
---

# Como instalar fontes em diferentes plataformas

Muitas ferramentas de terminal modernas e soluções de embelezamento de UI dependem de pacotes de fontes adicionais para exibir corretamente ícones, símbolos ou caracteres decorativos. Casos de uso comuns incluem:

- **Exibição aprimorada de listagem de arquivos**: ferramentas como o `lsd` melhoram a legibilidade com ícones de tipo de arquivo
- **Prompts de terminal embelezados**: ferramentas como [starship](/pt-br/mod/starship.md), [ohmyposh](/pt-br/mod/ohmyposh.md) e [x theme](/pt-br/mod/theme.md) dependem de fontes para exibir o status do Git, pequenos ícones e outras informações decorativas

Essas ferramentas normalmente usam fontes patcheadas do projeto [Nerd Fonts](https://www.nerdfonts.com/). As Nerd Fonts incluem versões patcheadas de fontes populares (como FiraCode, Hack, JetBrains Mono etc.) que integram os símbolos do Powerline e milhares de ícones.

::::ol
:::li Baixar e instalar fontes
Use o módulo `x font` para encontrar e baixar fontes:

```bash
# Ativa a TUI interativa do fzf para selecionar e baixar fontes
x font i

# Baixa uma fonte específica direto
x font install nerd/FiraCode
```

> Para mais detalhes sobre o módulo `x font`, veja a [documentação dedicada](/pt-br/mod/font/cookbook-1.md).
:::

:::li Configurar a fonte do terminal
Depois de instalar as fontes no sistema, você precisa configurar manualmente o emulador de terminal para usá-las.

**Windows Terminal**
1. Abra as Configurações do Terminal --> Selecione "Defaults" --> Clique em "Appearance" --> Escolha a fonte de sua preferência no campo Font face --> Clique em "Save"
   ![terminal_font.win](/pt-br/image/start/terminal_font.win.1.webp)
2. Como alternativa, abra o `settings.json` do terminal e defina `font.face` com o nome da fonte desejada:
   ```json
   "profiles": {
      "defaults": {
         "font": {
            "face": "FiraCode Nerd Font Mono"
         }
      }
   }
   ```

Depois da configuração, reinicie o terminal para garantir que a fonte entre em vigor.

**Terminal do macOS**
1. Abra as Configurações do Terminal --> Selecione "Profile" --> Clique em "Change" font --> Escolha a fonte de sua preferência no campo Font
   ![terminal_font.darwin](/pt-br/image/start/terminal_font.darwin.1.webp)

Depois da configuração, reinicie o terminal para garantir que a fonte entre em vigor.

Se os ícones ainda não aparecerem corretamente, verifique se o nome da fonte está corretamente definido no terminal, ou tente trocar por outra variante de Nerd Font.
:::
::::

## Perguntas frequentes

:::details Como configurar as fontes em outros emuladores de terminal e editores de código? {open}

Para os métodos de configuração de mais emuladores de terminal e editores de código, veja a [documentação dedicada](/pt-br/mod/font/cookbook-2.md).
:::
