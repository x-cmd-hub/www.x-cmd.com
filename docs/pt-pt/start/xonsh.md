---
url: /pt-pt/start/xonsh.md
---

<h1 class="visually-hidden">Xonsh</h1>

## Visão geral

O xonsh é um shell apoiado em Python que permite misturar comandos de Python e de shell na linha de comandos. O kit de ferramentas do x-cmd integra-se no xonsh para ampliar a sua funcionalidade e melhorar a experiência de utilização.

## Instalar o x-cmd

::::ol
:::li Usar o curl
```sh
curl https://get.x-cmd.com | sh
xonsh
```
:::

:::li Usar o wget
```sh
wget -O- https://get.x-cmd.com | sh
xonsh
```
:::

:::li Ativar uma instalação existente do x-cmd
Se o x-cmd já estiver instalado, mas os comandos não forem encontrados no xonsh:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x onsh --setup'
xonsh
```
:::
::::

## O que o `x onsh --setup` muda no .xonshrc

Ao executar `x onsh --setup`, o x-cmd adiciona uma linha de inicialização ao `$HOME/.xonshrc` para ativar o módulo [x-cmd xonshrc](https://github.com/x-cmd/x-cmd/blob/main/mod/onsh/lib/rc/xonshrc) quando o xonsh arranca.

### Código de ativação

```
test -e "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" && source "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" # boot up x-cmd.
```

- Termina com o comentário de marcação `# boot up x-cmd.`
- Finalidade: importar as funções melhoradas e acrescentar entradas ao PATH
- Estratégia: eliminar o mínimo possível de código do .xonshrc para não perder a configuração do utilizador

:::tip Recomendação de configuração
Se instalares ferramentas pelo x-cmd (como starship e asdf) que precisem de ativação ou configuração no .xonshrc, coloca o teu código de configuração **depois** do código de ativação do x-cmd.
:::

## Perguntas frequentes

:::details Status do suporte {open}
**Sistemas e ambientes compatíveis:** Linux, MacOS, WSL, Cygwin, MSYS2 (como o Gitbash)

**Ferramentas oferecidas pelo x-cmd:**
- [Wrappers de comandos comuns](/pt-pt/mod/zuz.md): cd, ip, ps, tar, apt, brew etc., mais inteligentes do que os comandos nativos
- [Gestão leve de pacotes](/pt-pt/pkg/.md): implementado em shell e awk para obter rapidamente os softwares mais usados
- [CLI prática de sites](/pt-pt/mod/cht.md): wrappers de API para github.com, cht.sh etc.
- [Ferramentas de IA](/pt-pt/mod/openai.md): CLI para ChatGPT/Gemini/Jina.ai etc.

**Nota**: o suporte acima está em Beta.
:::

:::details Problemas atuais {open}
1. **Problema na chamada de comandos @**

   No xonsh, `@<name>` é interpretado como uma anotação. Quando não é passado nenhum argumento (como em `@gemini`), o xonsh fica à espera de uma função decorada. Para evitar isso, digita `;`, por exemplo `@gemini ;`.

2. **Problema com pipes**

   Ao tentar envolver comandos do x em funções para aceder às variáveis de ambiente do xonsh, o tratamento e a deteção de pipes ficam complicados. Por isso, o comando x desativa as variáveis de ambiente e usa passagem por ficheiro para que os pipes funcionem corretamente.
:::
