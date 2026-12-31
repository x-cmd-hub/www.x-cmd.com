---
url: /pt-br/start/tcsh.md
---

<h1 class="visually-hidden">tcsh</h1>

## Visão geral

O tcsh é um C shell com completion programável na linha de comando, edição de linha de comando e outros recursos. O kit de ferramentas x-cmd se integra ao tcsh para aprimorar sua funcionalidade e a experiência de uso.

## Instalando o x-cmd

::::ol
:::li Usando curl
Baixe e instale o x-cmd no tcsh usando curl:

```sh
curl https://get.x-cmd.com | sh
tcsh
```
:::

:::li Usando wget
Baixe e instale o x-cmd no tcsh usando wget:

```sh
wget -O- https://get.x-cmd.com | sh
tcsh
```
:::

:::li Ativando uma instalação do x-cmd já existente
Se o x-cmd já estiver instalado, mas os comandos não forem encontrados no tcsh, rode o comando a seguir para ativá-lo:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x tcsh --setup'
tcsh
```
:::
::::

## Perguntas frequentes

:::details Status de suporte {open}
**Sistemas/Ambientes suportados:** Linux, MacOS, WSL, Cygwin, MSYS2 (como o Gitbash)

**Ferramentas oferecidas pelo x-cmd:**
- [Wrappers de comandos comuns](/pt-br/mod/zuz.md): cd, ip, ps, tar, apt, brew etc., mais inteligentes que os comandos nativos
- [Gerenciamento leve de pacotes](/pt-br/pkg/.md): implementado em shell e awk para obter rapidamente softwares comuns
- [CLI de sites práticos](/pt-br/mod/cht.md): wrappers de API para github.com, cht.sh etc.
- [Ferramentas de IA](/pt-br/mod/openai.md): CLI para ChatGPT/Gemini/Jina.ai etc.

**Nota**: o suporte acima está atualmente em Beta.
:::
