---
url: /pt-br/start/xonsh.md
---

<h1 class="visually-hidden">Xonsh</h1>

## Visão geral

O xonsh é um shell apoiado em Python que permite misturar comandos de Python e de shell na linha de comando. O kit de ferramentas do x-cmd se integra ao xonsh para ampliar a funcionalidade e melhorar a experiência de uso.

## Instalando o x-cmd

::::ol
:::li Usando o curl
```sh
curl https://get.x-cmd.com | sh
xonsh
```
:::

:::li Usando o wget
```sh
wget -O- https://get.x-cmd.com | sh
xonsh
```
:::

:::li Ativando uma instalação existente do x-cmd
Se o x-cmd já está instalado, mas os comandos não são encontrados no xonsh:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x onsh --setup'
xonsh
```
:::
::::

## O que o `x onsh --setup` muda no .xonshrc

Ao rodar `x onsh --setup`, uma linha de inicialização é adicionada ao `$HOME/.xonshrc` para habilitar o módulo [x-cmd xonshrc](https://github.com/x-cmd/x-cmd/blob/main/mod/onsh/lib/rc/xonshrc) quando o xonsh sobe.

### Código de ativação

```
test -e "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" && source "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" # boot up x-cmd.
```

- Termina com o comentário marcador `# boot up x-cmd.`
- Finalidade: importar as funções aprimoradas e adicionar entradas no PATH
- Estratégia: eliminar o mínimo possível de código do .xonshrc para não perder a configuração do usuário

:::tip Recomendação de configuração
Se você instalar ferramentas pelo x-cmd (como starship e asdf) que precisem de ativação ou configuração no .xonshrc, coloque o seu código de configuração **depois** do código de ativação do x-cmd.
:::

## FAQ

:::details Status do suporte {open}
**Sistemas e ambientes suportados:** Linux, MacOS, WSL, Cygwin, MSYS2 (como o Gitbash)

**Ferramentas oferecidas pelo x-cmd:**
- [Wrappers de comandos comuns](/pt-br/mod/zuz.md): cd, ip, ps, tar, apt, brew etc., mais inteligentes que os comandos nativos
- [Gerenciamento leve de pacotes](/pt-br/pkg/.md): implementado em shell e awk para obter rápido os softwares mais usados
- [CLI prática de sites](/pt-br/mod/cht.md): wrappers de API para github.com, cht.sh etc.
- [Ferramentas de IA](/pt-br/mod/openai.md): CLI para ChatGPT/Gemini/Jina.ai etc.

**Nota**: o suporte acima está em Beta.
:::

:::details Problemas atuais {open}
1. **Problema na chamada de comandos @**

   No xonsh, `@<name>` é interpretado como uma anotação. Quando nenhum argumento é passado (como em `@gemini`), o xonsh fica esperando uma função decorada. Para evitar isso, digite `;`, por exemplo `@gemini ;`.

2. **Problema com pipes**

   Ao tentar envolver comandos do x em funções para acessar as variáveis de ambiente do xonsh, o tratamento e a detecção de pipes ficam complicados. Por isso, o comando x desativa as variáveis de ambiente e usa passagem por arquivo, para que os pipes funcionem corretamente.
:::
