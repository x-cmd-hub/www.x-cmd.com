---
url: /pt-br/start/alacritty.md
---

# Alacritty - um emulador de terminal OpenGL rápido e multiplataforma

O **Alacritty** é um emulador de terminal construído pensando em desempenho, amplamente popular entre desenvolvedores pelo seu **design minimalista, velocidade excepcional** e **compatibilidade multiplataforma**. Desenvolvido em Rust e usando OpenGL para renderização acelerada por GPU, mantém a rolagem suave e a responsividade mesmo em cenários com muito texto.

Diferente de muitos terminais que integram recursos complexos como abas, conexões remotas e layouts de múltiplos painéis, o Alacritty foca em **fazer uma coisa e fazê-la bem**: oferecer uma **experiência de terminal rápida, estável e esteticamente agradável**. Se você é apaixonado por linha de comando, administrador de sistemas ou programador em busca de uma ferramenta de terminal limpa e altamente eficiente, o Alacritty é uma escolha ideal.

![alacritty.bat](/pt-br/image/start/alacritty.bat.webp)

## Instalação

O Alacritty suporta as plataformas principais. Os usuários podem escolher entre os pacotes pré-compilados oficiais ou compilar a partir do código-fonte, conforme a necessidade.

::::ul
:::li Windows
Há dois métodos de instalação disponíveis:

- **[Installer (.msi)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-installer.msi](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-installer.msi) — clique para instalar automaticamente e criar um atalho no menu Iniciar
- **[Portable (.exe)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-portable.exe](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-portable.exe) — adequado para rodar de um pen drive ou em ambientes sem instalação
:::

:::li Linux
O Alacritty não oferece pacotes pré-compilados para todas as distribuições, mas pode ser compilado facilmente a partir do código-fonte:

1. Instale as dependências (usando o Ubuntu como exemplo):
   ```bash
   sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```

2. Instale o toolchain do Rust:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup override set stable
   rustup update stable
   ```

3. Clone o código-fonte e compile:
   ```bash
   git clone https://github.com/alacritty/alacritty.git
   cd alacritty
   cargo build --release
   ```

O binário compilado fica em `target/release/alacritty`.

👉 Veja as instruções completas de instalação: [Guia de Instalação no Linux](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)
:::

:::li macOS
Pacote `.dmg` oficial disponível: [Alacritty-v0.15.1.dmg](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1.dmg)

Depois do download, dê dois cliques para abrir e arraste o **Alacritty** para a pasta Applications para concluir a instalação.

Ou instale via Homebrew:
```bash
brew install --cask alacritty
```
:::
::::

## Configuração

O Alacritty usa o formato TOML nos arquivos de configuração, que são claros, legíveis e fáceis de modificar. Os usuários podem ajustar livremente estilos de fonte, esquemas de cor, atalhos de teclado, estilos de cursor, comportamento da janela e outros detalhes pelo arquivo de configuração.

::::ul
:::li Local do arquivo de configuração
- Linux/macOS: `~/.config/alacritty/alacritty.toml`
- Windows: `%APPDATA%\alacritty\alacritty.toml`

Se nenhum arquivo de configuração for encontrado na primeira execução, o Alacritty usa os padrões embutidos.
:::

:::li Exemplo de configuração de fonte
Configure o Alacritty para usar `FiraCode Nerd Font` no tamanho 14:

```toml
[font]
normal.family = "FiraCode Nerd Font"
size = 14.0
```

Para uma documentação de configuração mais completa, veja: [Manual oficial de configuração](https://alacritty.org/config-alacritty.html)
:::

:::li Usando com o X-CMD
Depois de configurar a fonte, use o módulo `theme` do `x-cmd` para trocar o estilo do tema com um comando:

```bash
x theme --app
```

![alacritty.theme.1](/pt-br/image/start/alacritty.theme.1.webp)

Você também pode usar as ferramentas de embelezamento de terceiros integradas ao `x-cmd`, como o [Oh My Posh](/pt-br/mod/ohmyposh.md) e o [Starship](/pt-br/mod/starship.md):

![alacritty.theme.2](/pt-br/image/start/alacritty.theme.2.webp)
:::
::::

## Recursos do projeto

- Repositório no GitHub: [github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)
- Repositório de esquemas de cor: [alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
