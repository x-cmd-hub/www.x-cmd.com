---
url: /pt-pt/start/fish.md
---

<h1 class="visually-hidden">fish</h1>

## Visão geral

O fish (Friendly Interactive Shell) é um shell de linha de comandos inteligente e amigável. O kit de ferramentas x-cmd integra-se no fish para trazer mais prazer e eficiência à tua jornada na linha de comandos.

## Instalar o x-cmd

::::ol
:::li Instalação numa linha
Instala usando o curl ou o wget:

```bash
curl https://get.x-cmd.com | sh
```

ou

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li Carregamento automático no arranque
Configura o fish para carregar o x-cmd automaticamente no arranque:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Se o comando x já estiver disponível no shell atual (como o bash), podes usar:

```bash
x fish --setup
```
:::
::::

:::info Dicas
- Não tem o fish instalado? O `x fish` descarrega e inicia a versão estável mais recente para ti
- O `x fish` prefere usar o fish instalado no sistema; se não o encontrar, descarrega-o automaticamente
:::

## Personalização de temas

Embora o [módulo theme](/pt-pt/mod/theme.md) do x-cmd só suporte shells POSIX, podes usar os temas do ohmyposh e do starship através do x-cmd:

```bash
x starship
```

```bash
x ohmyposh
```

O x-cmd oferece os módulos dedicados [starship](/pt-pt/mod/starship.md) e [ohmyposh](/pt-pt/mod/ohmyposh.md), com instalação, configuração e pré-visualização automáticas dos temas.

:::info Observações importantes
- Depois de definir um tema, o fish carrega-o automaticamente ao iniciar com o x-cmd, sem precisar de configuração manual
- O ohmyposh tem suporte limitado a versões do fish abaixo da 3.3. Recomenda-se atualizar para a 3.3 ou superior, ou usar o starship
:::

## Completamentos inteligentes

Depois de iniciar o x-cmd, os recursos de completamento de comandos do fish são ativados automaticamente.

## Como funciona `x fish --setup`

Por defeito, o fish carrega o ficheiro `$HOME/.config/fish/config.fish`. O `x fish --setup` acrescenta isto no início:

```fish
test ! -e "$HOME/.x-cmd.root/local/data/fish/rc.fish" || source "$HOME/.x-cmd.root/local/data/fish/rc.fish"  # boot up x-cmd.
```

Ele também inicializa o ficheiro `$HOME/.x-cmd.root/local/data/fish/rc.fish`. O código-fonte está disponível no [repositório do x-cmd](https://github.com/x-cmd/x-cmd/blob/main/mod/fish/lib/rc/rc.fish).

## `x fish`: executar scripts Fish

Mesmo sem o fish pré-instalado, podes usar o `x fish` para descarregar e executar scripts fish:

```bash
x fish                  # shell fish interativo

x hi.fish               # executa hi.fish no diretório atual
x fish hi.fish          # comando equivalente

x ljh:hi.fish           # executa o script partilhado pelo autor ljh no hub do x-cmd
x fish ljh:hi.fish      # comando equivalente
```

Para mais informações sobre o [serviço hub do x-cmd](https://hub.x-cmd.com), vê a [documentação do módulo hub](/pt-pt/mod/hub.md).

## Usar o x-cmd em scripts Fish

### x-cmd já instalado

Se o x-cmd já estiver instalado no ambiente, usa o `x fish` para executar scripts:

```fish
# compatíveis a partir da v0.5.10
source $HOME/.x-cmd.root/boot/rc.fish

# Agora podes usar os comandos x no script
```

**Observações:**
- Diferente dos demais shells, o fish carrega o `config.fish` por defeito ao executar scripts (modo não interativo)
- Usa a opção `--no-config` ou `-N` para impedir o carregamento

### Instalar o x-cmd a pedido

Instala o x-cmd a pedido em scripts fish (garante que o curl ou o wget esteja instalado):

```fish
test -f "$HOME/.x-cmd.root/X" || ! command -v curl || curl https://get.x-cmd.com | sh
test -f "$HOME/.x-cmd.root/X" || ! command -v wget || wget -O- https://get.x-cmd.com | sh

# compatíveis a partir da v0.5.10
source $HOME/.x-cmd.root/boot/rc.fish
# Agora podes usar os comandos x no script
```

Se tiveres alguma dúvida, fica à vontade para [enviar o teu feedback](/pt-pt/start/community.md) no [repositório do x-cmd](https://github.com/x-cmd/x-cmd).
