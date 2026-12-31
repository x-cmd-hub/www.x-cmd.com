---
url: /pt-br/mod/font/cookbook-2.md
---

# Um passo crucial depois da instalação da fonte: configurando emuladores de terminal e editores

**Atenção:** apenas instalar a fonte no seu sistema (por exemplo, com o comando `x font install`) não significa automaticamente que o seu emulador de terminal ou editor de código vai usá-la! Você precisa configurar manualmente esses aplicativos para que usem a fonte recém-instalada, principalmente no caso de fontes como a Nerd Font, que incluem símbolos especiais.

Abaixo estão exemplos de métodos de configuração para emuladores de terminal e editores de código mais comuns:

## Terminal integrado do VS Code

1.  Vá até Settings, no canto inferior esquerdo.
2.  Na barra de busca, digite `terminal.integrated.fontFamily`.
3.  Defina o valor para o nome da sua Nerd Font instalada, por exemplo, `"FriaCode Nerd Font"`.
4.  Em seguida, busque por `terminal.integrated.fontLigatures` e marque esta opção para habilitar as ligatures de fonte (se a fonte suportar).

ou adicione um item de configuração JSON

```json{2}
{
  "terminal.integrated.fontFamily": "FiraCode Nerd Font"
}
```

## Windows Terminal (Windows)

1.  Abra as configurações do Terminal pelo atalho <kbd>Ctrl</kbd> + <kbd>,</kbd>.
2.  Selecione 'Defaults' --> clique para modificar 'Appearance' --> escolha a fonte desejada na seção 'Font face' --> clique em 'Save'.
    ![terminal_font.win](/pt-br/image/start/terminal_font.win.1.webp)
2.  Como alternativa, na barra de navegação à esquerda, selecione o `Profile` que quiser configurar (por exemplo, `PowerShell`, `CMD`, `WSL`).
3.  Ou acesse e edite o arquivo `settings.json` pelo botão "Open JSON File", no canto inferior esquerdo da interface de `Settings`:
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

1.  Abra as configurações do Terminal pelo atalho <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Navegue até `Profiles` -> `Text`.
3.  Na seção `Font`, busque e selecione a fonte.
4.  Escolha a sua Nerd Font instalada na lista, por exemplo, `Fira Code Nerd Font`.
5.  Se a fonte suportar ligatures (por exemplo, a Fira Code), marque `Use ligatures` para habilitá-las.

![iTerm2-SetupFont](/pt-br/image/mod/font.2_1.webp)

## Terminal.app (macOS)

1.  Abra as configurações do Terminal pelo atalho <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Selecione 'Profiles' --> clique em 'Change...' para Font --> escolha a fonte desejada na seção 'Font face'.
    ![Terminal.app-SetupFont](/pt-br/image/start/terminal_font.darwin.1.webp)

## Warp (multiplataforma)

1. Clique no avatar no canto superior direito -> selecione 'Settings'.
2. Busque pela configuração 'font' -> selecione a fonte correspondente.

![Warp-SetupFont](/pt-br/image/mod/font.2_2.webp)

## Alacritty (multiplataforma)

1.  Edite o seu arquivo de configuração `alacritty.yml` (normalmente em `~/.config/alacritty/alacritty.yml`).
2.  Localize a seção `font` e modifique o `family` de `normal`, `bold` e `italic` para o nome da sua Nerd Font instalada.
    ```yaml
    font:
      normal:
        family: FriaCode Nerd Font # Substitua pelo nome da fonte instalada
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

1.  Edite o seu arquivo de configuração `kitty.conf` (normalmente em `~/.config/kitty/kitty.conf`).
2.  Acrescente ou modifique as linhas a seguir:

    ```properties
    font_family         FriaCode Nerd Font # Substitua pelo nome da fonte instalada
    bold_font           auto
    italic_font         auto
    font_size           14.0 # Tamanho da fonte, ajustável conforme necessário
    disable_ligatures   never # Habilitar ligaduras
    ```

## Ghostty (multiplataforma)

Edite o seu arquivo de configuração `config` (normalmente em `~/.config/ghostty/config`)

```properties{1}
font-family = FriaCode Nerd Font
font-style = Medium
font-size = 18
```

## GNOME Terminal (Linux)

1.  Abra o `GNOME Terminal` -> clique com o botão direito ou selecione na navegação -> `Preferences`.
2.  Selecione o `Profile` que quiser configurar.
3.  Na aba `Text`, marque `Custom font`.
4.  Clique no botão de seleção de fonte e escolha a sua Nerd Font instalada.

## Konsole (Linux)

1. Na barra de navegação, selecione 'Settings' para abrir as configurações.
2. Em `Profiles`, clique em 'New' ou 'Edit' para o `Profile` desejado.
3. Depois de preencher a configuração, selecione 'Appearance' -> clique em Font 'Choose...' e escolha a sua Nerd Font instalada.

## Termux (Android)

1. Renomeie o arquivo de fonte desejado e mova-o para `~/.termux/font.ttf`.
2. Rode o comando `termux-reload-settings` para aplicar as mudanças.

:::tip
Depois de baixar os recursos de fonte com o módulo `font`, ele detecta se o ambiente é um Termux e entra em um modo de seleção interativa de fonte única. Pressionar <kbd>Enter</kbd> depois de selecionar executa automaticamente as operações acima para habilitar a fonte.

```sh
x font
```
:::

## Verificando a ativação da fonte

Depois de concluir a configuração, não se esqueça de **reiniciar** o seu emulador de terminal ou editor de código. Em seguida, você pode usar os métodos a seguir para verificar se a fonte está sendo exibida corretamente:

*   **Exibir símbolos do Powerline/Oh My Posh/Starship:** se você usa essas ferramentas, observe se o seu prompt mostra as setas, os galhos, os cadeados e outros símbolos especiais corretos. Essa é a forma mais direta de verificar se o conjunto de caracteres de ícones da Nerd Font está ativo.
*   **Exibir ícones de tipo de arquivo:** use o comando `x yazi` ou `x eza -l --icons`. Se o seu gerenciador de arquivos ou tema (como o `lsd` ou o `eza` com Nerd Font) suportar isso, os ícones de arquivos e pastas serão exibidos.
*   **Exibir emojis:** tente digitar alguns caracteres de emoji no terminal (por exemplo, `😀🚀✨`) para ver se eles aparecem corretamente em cores.
*   **Ligatures de código:** se você instalou uma fonte que suporta ligatures (como a Fira Code), digite `->`, `=>`, `!=`, `===` etc. no terminal ou no VS Code para ver se eles se fundem em um único símbolo mais estético.

Se todas essas etapas de verificação derem certo, parabéns! A sua nova fonte foi ativada com sucesso no terminal e no editor!
