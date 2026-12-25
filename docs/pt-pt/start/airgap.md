---
url: /pt-pt/start/airgap.md
---

# Instalação em redes isoladas

Para instalar o x-cmd sem acesso à internet, existem duas opções:

- **Opção 1**: deploy num clique via SSH (com o x-cmd instalado numa máquina externa)
- **Opção 2**: pacote de instalação manual (sem o x-cmd instalado na máquina externa)

## Opção 1: deploy num clique via SSH

Se já usas o x-cmd, este é o método mais rápido.

::::ol
:::li Executa o comando de deploy
Envia da máquina externa para a máquina de destino:

```bash
x ssh setup user@hostname
```

Isto faz automaticamente: empacota o código do x-cmd → envia por SSH/SCP → executa a instalação → configura o arranque.
:::

:::li Verifica a instalação
Entra via SSH na máquina de destino e confirma:

```bash
ssh user@hostname
x version
```
:::
::::

:::tip Pré-requisitos
- A máquina externa tem o x-cmd instalado
- É possível entrar via SSH na máquina de destino
- Só o código é transferido, **não** as configurações personalizadas
:::

## Opção 2: pacote de instalação manual

Se ainda não tens o x-cmd, ou não consegues entrar via SSH nas máquinas internas, usa o pacote de instalação.

::::ol
:::li Baixa, transfere e instala
Descarrega na máquina externa, transfere para a interna e instala:

```bash
# 1. Descarrega na máquina externa
curl --fail -L https://raw.githubusercontent.com/x-cmd/release/main/dist/latest.tgz > latest.tgz

# 2. Copia o latest.tgz para a máquina interna e depois extrai e instala
mkdir -p ./tmp/latest
tar -zxf latest.tgz -C ./tmp/latest/
./tmp/latest/mod/boot/lib/setup-x-cmd.sh
```
:::

:::li Verifica a instalação
Recarrega a configuração do shell:

```bash
source ~/.bashrc
x version
```
:::
::::

## Comparação

| Aspeto | Opção 1: deploy via SSH | Opção 2: pacote manual |
|--------|-------------------------|--------------------------|
| Pré-requisito | A máquina externa **tem** o x-cmd | A máquina externa **não precisa** do x-cmd |
| Rede | Exige SSH | Totalmente offline |
| Passos | Um comando | Descarregar → Transferir → Extrair → Instalar |
| Caso de uso | Máquinas internas acessíveis via SSH | Ambientes totalmente isolados |

## Recursos disponíveis após a instalação

Os seguintes recursos funcionam totalmente offline:

::::ul
:::li Experiência de shell
Personalização do [theme](/pt-pt/mod/theme.md), conclusão inteligente com Tab, realce de sintaxe, histórico melhorado, salto rápido entre diretórios
:::

:::li Ferramentas de ficheiro e de sistema
Listagem de ficheiros melhorada ([ls](/pt-pt/mod/ls.md)), operações de path ([path](/pt-pt/mod/path.md)), visualização de processos ([ps](/pt-pt/mod/ps.md)), uso de disco ([df](/pt-pt/mod/df.md))
:::

:::li Ferramentas de desenvolvimento
Melhorias do Git ([git](/pt-pt/mod/git.md)), configuração do Git ([gitconfig](/pt-pt/mod/gitconfig.md)), hooks do Git ([githook](/pt-pt/mod/githook.md)), atalhos do Docker ([docker](/pt-pt/mod/docker.md))
:::

:::li IA e LLM local
Compatibilidade com frameworks de LLM local ([llmf](/pt-pt/mod/llmf.md)) — chama modelos open source instalados localmente
:::
::::

:::warning Recursos limitados
Estes exigem acesso à internet:
- Instalação de pacotes ([env](/pt-pt/mod/env.md), [install](/pt-pt/mod/install.md))
:::

## Leitura complementar

- [Início rápido dos módulos](/pt-pt/mod/get-started.md) — Aprende a usar os módulos do x-cmd
- [Módulo theme](/pt-pt/mod/theme.md) — Configura a aparência do terminal
- [Módulo LLMF](/pt-pt/mod/llmf.md) — Compatibilidade com frameworks de LLM local
