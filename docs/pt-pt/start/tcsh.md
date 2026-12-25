---
url: /pt-pt/start/tcsh.md
---

<h1 class="visually-hidden">tcsh</h1>

## Visão geral

O tcsh é um C shell com completamento programável na linha de comandos, edição de linha de comandos e outros recursos. O kit de ferramentas x-cmd integra-se no tcsh para melhorar a sua funcionalidade e a experiência de utilização.

## Instalar o x-cmd

::::ol
:::li Usar o curl
Descarrega e instala o x-cmd no tcsh usando o curl:

```sh
curl https://get.x-cmd.com | sh
tcsh
```
:::

:::li Usar o wget
Descarrega e instala o x-cmd no tcsh usando o wget:

```sh
wget -O- https://get.x-cmd.com | sh
tcsh
```
:::

:::li Ativar uma instalação do x-cmd já existente
Se o x-cmd já estiver instalado, mas os comandos não forem encontrados no tcsh, executa o comando a seguir para o ativar:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x tcsh --setup'
tcsh
```
:::
::::

## Perguntas frequentes

:::details Status de suporte {open}
**Sistemas e ambientes compatíveis:** Linux, MacOS, WSL, Cygwin, MSYS2 (como o Gitbash)

**Ferramentas oferecidas pelo x-cmd:**
- [Wrappers de comandos comuns](/pt-pt/mod/zuz.md): cd, ip, ps, tar, apt, brew etc., mais inteligentes do que os comandos nativos
- [Gestão leve de pacotes](/pt-pt/pkg/.md): implementado em shell e awk para obter rapidamente os softwares mais comuns
- [CLI prática de sites](/pt-pt/mod/cht.md): wrappers de API para github.com, cht.sh etc.
- [Ferramentas de IA](/pt-pt/mod/openai.md): CLI para ChatGPT/Gemini/Jina.ai etc.

**Nota**: o suporte acima está atualmente em Beta.
:::
