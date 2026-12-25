---
url: /pt-pt/mod/font/cookbook-2.md
---

# Um passo crucial depois da instalação da fonte: configurar emuladores de terminal e editores

**Atenção:** apenas instalar a fonte no teu sistema (por exemplo, com o comando `x font install`) não significa automaticamente que o teu emulador de terminal ou editor de código vai usá-la! Tu precisas configurar manualmente essas aplicações para que usem a fonte recém-instalada, principalmente no caso de fontes como a Nerd Font, que incluem símbolos especiais.

Abaixo estão exemplos de métodos de configuração para emuladores de terminal e editores de código mais comuns:

## Terminal integrado do VS Code

1.  Vai até Settings, no canto inferior esquerdo.
2.  Na barra de pesquisa, digita `terminal.integrated.fontFamily`.
3.  Define o valor para o nome da tua Nerd Font instalada, por exemplo, `"FriaCode Nerd Font"`.
4.  Em seguida, procura por `terminal.integrated.fontLigatures` e marca esta opção para ativar as ligatures de fonte (se a fonte suportar).

ou adiciona um item de configuração JSON

```json{2}
{
  "terminal.integrated.fontFamily": "FiraCode Nerd Font"
}
```

## Windows Terminal (Windows)

1.  Abre as configurações do Terminal pelo atalho <kbd>Ctrl</kbd> + <kbd>,</kbd>.
2.  Seleciona 'Defaults' --> clica para modificar 'Appearance' --> escolhe a fonte desejada na secção 'Font face' --> clica em 'Save'.
    ![terminal_font.win](/pt-pt/image/start/terminal_font.win.1.webp)
2.  Como alternativa, na barra de navegação à esquerda, seleciona o `Profile` que quiser configurar (por exemplo, `PowerShell`, `CMD`, `WSL`).
3.  Ou acesse e edita o ficheiro `settings.json` pelo botão "Open JSON File", no canto inferior esquerdo da interface de `Settings`:
    ```json{4-6}
    {
      "profiles": {
        "defaults": {
          "font": {
              "face": "FiraCode Nerd Font Mono"
          }
        }
      }
    }
    ```

## iTerm2 (macOS)

1.  Abre as configurações do Terminal pelo atalho <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Navega até `Profiles` -> `Text`.
3.  Na secção `Font`, procura e seleciona a fonte.
4.  Escolhe a tua Nerd Font instalada na lista, por exemplo, `Fira Code Nerd Font`.
5.  Se a fonte suportar ligatures (por exemplo, a Fira Code), marca `Use ligatures` para habilitá-las.

![iTerm2-SetupFont](/pt-pt/image/mod/font.2_1.webp)

## Terminal.app (macOS)

1.  Abre as configurações do Terminal pelo atalho <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Seleciona 'Profiles' --> clica em 'Change...' para Font --> escolhe a fonte desejada na secção 'Font face'.
    ![Terminal.app-SetupFont](/pt-pt/image/start/terminal_font.darwin.1.webp)

## Warp (multiplataforma)

1. Clica no avatar no canto superior direito -> seleciona 'Settings'.
2. Procura pela configuração 'font' -> seleciona a fonte correspondente.

![Warp-SetupFont](/pt-pt/image/mod/font.2_2.webp)

## Alacritty (multiplataforma)

1.  Edita o teu ficheiro de configuração `alacritty.yml` (normalmente em `~/.config/alacritty/alacritty.yml`).
2.  Localize a secção `font` e modifica o `family` de `normal`, `bold` e `italic` para o nome da tua Nerd Font instalada.
    ```yaml
    font:
      normal:
        family: FriaCode Nerd Font # Substitui pelo nome da fonte instalada
        style: Regular
      bold:
        family: FriaCode Nerd Font
        style: Bold
      italic:
        family: FriaCode Nerd Font
        style: Italic
      size: 14.0 # Tamanho da fonte, ajustável conforme necessário
    ```

## Kitty (multiplataforma)

1.  Edita o teu ficheiro de configuração `kitty.conf` (normalmente em `~/.config/kitty/kitty.conf`).
2.  Acrescenta ou modifica as linhas a seguir:

    ```properties
    font_family         FriaCode Nerd Font # Substitui pelo nome da fonte instalada
    bold_font           auto
    italic_font         auto
    font_size           14.0 # Tamanho da fonte, ajustável conforme necessário
    disable_ligatures   never # Ativar ligaduras
    ```

## Ghostty (multiplataforma)

Edita o teu ficheiro de configuração `config` (normalmente em `~/.config/ghostty/config`)

```properties{1}
font-family = FriaCode Nerd Font
font-style = Medium
font-size = 18
```

## GNOME Terminal (Linux)

1.  Abre o `GNOME Terminal` -> clica com o botão direito ou seleciona na navegação -> `Preferences`.
2.  Seleciona o `Profile` que quiser configurar.
3.  No separador `Text`, marca `Custom font`.
4.  Clica no botão de seleção de fonte e escolhe a tua Nerd Font instalada.

## Konsole (Linux)

1. Na barra de navegação, seleciona 'Settings' para abrir as configurações.
2. Em `Profiles`, clica em 'New' ou 'Edit' para o `Profile` desejado.
3. Depois de preencher a configuração, seleciona 'Appearance' -> clica em Font 'Choose...' e escolhe a tua Nerd Font instalada.

## Termux (Android)

1. Renomeia o ficheiro de fonte desejado e move-o para `~/.termux/font.ttf`.
2. Executa o comando `termux-reload-settings` para aplicar as mudanças.

:::tip
Depois de descarregar os recursos de fonte com o módulo `font`, ele deteta se o ambiente é um Termux e entra num modo de seleção interativa de fonte única. Pressionar <kbd>Enter</kbd> depois de selecionar executa automaticamente as operações acima para ativar a fonte.

```sh
x font
```
:::

## Verificar a ativação da fonte

Depois de concluir a configuração, não te esqueças de **reiniciar** o teu emulador de terminal ou editor de código. Em seguida, tu podes usar os métodos a seguir para verificar se a fonte está a ser exibida corretamente:

*   **Exibir símbolos do Powerline/Oh My Posh/Starship:** se tu usas essas ferramentas, observa se o teu prompt mostra as setas, os galhos, os cadeados e outros símbolos especiais corretos. Essa é a forma mais direta de verificar se o conjunto de caracteres de ícones da Nerd Font está ativo.
*   **Exibir ícones de tipo de ficheiro:** usa o comando `x yazi` ou `x eza -l --icons`. Se o teu gestor de ficheiros ou tema (como o `lsd` ou o `eza` com Nerd Font) suportar isso, os ícones de ficheiros e pastas serão exibidos.
*   **Exibir emojis:** tenta digitar alguns caracteres de emoji no terminal (por exemplo, `😀🚀✨`) para ver se eles aparecem corretamente em cores.
*   **Ligatures de código:** se tu instalaste uma fonte que tem suporte a ligatures (como a Fira Code), digita `->`, `=>`, `!=`, `===` etc. no terminal ou no VS Code para ver se eles se fundem num único símbolo mais estético.

Se todas essas etapas de verificação derem certo, parabéns! A tua nova fonte foi ativada com sucesso no terminal e no editor!
