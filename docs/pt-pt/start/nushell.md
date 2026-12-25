---
url: /pt-pt/start/nushell.md
---

<h1 class="visually-hidden">Nushell</h1>

## Visão geral

O Nushell é um shell escrito em Rust que oferece uma interface de utilizador moderna e capacidades poderosas de processamento de dados. O kit de ferramentas x-cmd integra-se no Nushell para melhorar a sua funcionalidade e a experiência de utilização.

## Instalar o x-cmd

::::ol
:::li Instalação numa linha
Descarrega e instala o x-cmd no Nushell usando o curl ou o wget:

```bash
curl https://get.x-cmd.com | sh
```

ou

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li Ativar uma instalação do x-cmd já existente
Se o x-cmd já estiver instalado, mas os comandos não forem encontrados no Nushell:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x nu --setup'
nu
```
:::
::::

## Personalização de temas

Embora o [módulo theme](/pt-pt/mod/theme.md) do x-cmd só suporte shells POSIX, podes usar facilmente os temas do ohmyposh e do starship através do x-cmd:

```bash
x starship
```

```bash
x ohmyposh
```

O x-cmd oferece os módulos dedicados [starship](/pt-pt/mod/starship.md) e [ohmyposh](/pt-pt/mod/ohmyposh.md), com instalação, configuração e pré-visualização de temas automáticas. Os comandos unificados de controlo de temas permitem definir facilmente o tema da tua preferência.

## Como funciona `x nu --setup`

Ao executar `x nu --setup`, uma linha de inicialização é adicionada ao `$HOME/.config/nushell/env.nu`:

```
const ___X_CMD_ROOT = '$HOME/.x-cmd.root'; source $"($___X_CMD_ROOT)/local/data/nu/rc.nu"; # boot up x-cmd
```

Esta linha:
- Importa as funções melhoradas
- Acrescenta entradas ao PATH
- Inclui no final o comentário de marcação `# boot up x-cmd.`

:::tip Recomendação de configuração
Se instalares ferramentas pelo x-cmd (como starship, asdf) que precisem de ativação ou configuração no env.nu, coloca o código de configuração **depois** do código de ativação do x-cmd.
:::

## Perguntas frequentes

:::details Status de suporte {open}
1. **Tem suporte à instalação via pixi e à ativação automática**

2. **Suporte a aliases com prefixo @**
   - Os aliases que começam com @ são usados principalmente pelos módulos de LLM (como @gpt, @gemini, @o no módulo chat e @zh, @en no módulo writer)
   - Como o Nushell não tem suporte a aliases com prefixo @, os aliases do módulo writer são oferecidos como `a:en`, `a:zh`
   - Atualmente, os aliases não podem ser desativados no arranque via `x boot alias disable [c|xx|xw|xd|xg|xp|co|coco|chat|writer]` no Nushell

**Nota**: o suporte acima está atualmente em Beta.
:::

:::details Problemas atuais {open}
**Problema de pipe**: ao tentar envolver os comandos x em funções para aceder às variáveis de ambiente do Nushell, o tratamento e a deteção de pipes torna-se complicado. Por isso, o comando x atual desativa as variáveis de ambiente e usa passagem por ficheiro, para garantir que os pipes funcionem corretamente.
:::
