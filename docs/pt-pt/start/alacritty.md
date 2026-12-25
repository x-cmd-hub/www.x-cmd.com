---
url: /pt-pt/start/alacritty.md
---

# Alacritty - um emulador de terminal OpenGL rápido e multiplataforma

O **Alacritty** é um emulador de terminal construído a pensar no desempenho, amplamente popular entre os desenvolvedores pelo seu **design minimalista, velocidade excecional** e **compatibilidade multiplataforma**. Desenvolvido em Rust e usando OpenGL para renderização acelerada pela GPU, mantém a rolagem suave e a responsividade mesmo em cenários com grande volume de texto.

Ao contrário de muitos terminais que integram recursos complexos como separadores, ligações remotas e layouts de múltiplos painéis, o Alacritty concentra-se em **fazer uma coisa e fazê-la bem**: oferecer uma **experiência de terminal rápida, estável e esteticamente agradável**. Se és apaixonado por linhas de comando, administrador de sistemas ou programador à procura de uma ferramenta de terminal limpa e altamente eficiente, o Alacritty é uma escolha ideal.

![alacritty.bat](/pt-pt/image/start/alacritty.bat.webp)

## Instalação

O Alacritty tem suporte às plataformas principais. Os utilizadores podem escolher entre os pacotes pré-compilados oficiais ou compilar a partir do código-fonte, conforme a necessidade.

::::ul
:::li Windows
Há dois métodos de instalação disponíveis:

- **[Installer (.msi)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-installer.msi](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-installer.msi) — clica para instalar automaticamente e criar um atalho no menu Iniciar
- **[Portable (.exe)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-portable.exe](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-portable.exe) — adequado para executar a partir de um pen drive ou em ambientes sem instalação
:::

:::li Linux
O Alacritty não oferece pacotes pré-compilados para todas as distribuições, mas pode ser compilado facilmente a partir do código-fonte:

1. Instala as dependências (usando o Ubuntu como exemplo):
   ```bash
   sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```

2. Instala o toolchain do Rust:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup override set stable
   rustup update stable
   ```

3. Clona o código-fonte e compila:
   ```bash
   git clone https://github.com/alacritty/alacritty.git
   cd alacritty
   cargo build --release
   ```

O binário compilado fica em `target/release/alacritty`.

👉 Vê as instruções completas de instalação: [Guia de Instalação no Linux](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)
:::

:::li macOS
Pacote `.dmg` oficial disponível: [Alacritty-v0.15.1.dmg](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1.dmg)

Depois do download, clica duas vezes para abrir e arrasta o **Alacritty** para a pasta Applications para concluir a instalação.

Ou instala via Homebrew:
```bash
brew install --cask alacritty
```
:::
::::

## Configuração

O Alacritty usa o formato TOML nos ficheiros de configuração, que são claros, legíveis e fáceis de modificar. Os utilizadores podem ajustar livremente estilos de fonte, esquemas de cor, atalhos de teclado, estilos de cursor, comportamento da janela e outros detalhes no ficheiro de configuração.

::::ul
:::li Local do ficheiro de configuração
- Linux/macOS: `~/.config/alacritty/alacritty.toml`
- Windows: `%APPDATA%\alacritty\alacritty.toml`

Se, na primeira execução, não for encontrado nenhum ficheiro de configuração, o Alacritty usa as predefinições incorporadas.
:::

:::li Exemplo de configuração de fonte
Configura o Alacritty para usar `FiraCode Nerd Font` com o tamanho 14:

```toml
[font]
normal.family = "FiraCode Nerd Font"
size = 14.0
```

Para uma documentação de configuração mais completa, consulta o [Manual oficial de configuração](https://alacritty.org/config-alacritty.html)
:::

:::li Usar com o X-CMD
Depois de configurar a fonte, usa o módulo `theme` do `x-cmd` para trocar o tema com um comando:

```bash
x theme --app
```

![alacritty.theme.1](/pt-pt/image/start/alacritty.theme.1.webp)

Também podes usar as ferramentas de embelezamento de terceiros integradas no `x-cmd`, como o [Oh My Posh](/pt-pt/mod/ohmyposh.md) e o [Starship](/pt-pt/mod/starship.md):

![alacritty.theme.2](/pt-pt/image/start/alacritty.theme.2.webp)
:::
::::

## Recursos do projeto

- Repositório no GitHub: [github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)
- Repositório de esquemas de cor: [alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
