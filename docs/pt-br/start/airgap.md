---
url: /pt-br/start/airgap.md
---

# Instalação em redes isoladas

Para instalar o x-cmd sem acesso à internet, você tem duas opções:

- **Opção 1**: deploy em um clique via SSH (com o x-cmd instalado em uma máquina externa)
- **Opção 2**: pacote de instalação manual (sem o x-cmd instalado na máquina externa)

## Opção 1: deploy em um clique via SSH

Se você já usa o x-cmd, esse é o método mais rápido.

::::ol
:::li Rode o comando de deploy
Envie da máquina externa para o alvo interno:

```bash
x ssh setup user@hostname
```

Isso automaticamente: empacota o código do x-cmd → envia via SSH/SCP → roda a instalação → configura a partida.
:::

:::li Verifique a instalação
Entre via SSH na máquina de destino e confira:

```bash
ssh user@hostname
x version
```
:::
::::

:::tip Pré-requisitos
- A máquina externa tem o x-cmd instalado
- É possível entrar via SSH na máquina de destino
- Só o código é transferido, **não** as configurações customizadas
:::

## Opção 2: pacote de instalação manual

Se você ainda não tem o x-cmd, ou não consegue entrar via SSH nas máquinas internas, use o pacote de instalação.

::::ol
:::li Baixe, transfira e instale
Baixe na máquina externa, transfira para a interna e instale:

```bash
# 1. Baixe na máquina externa
curl --fail -L https://raw.githubusercontent.com/x-cmd/release/main/dist/latest.tgz > latest.tgz

# 2. Copie o latest.tgz para a máquina interna e então extraia e instale
mkdir -p ./tmp/latest
tar -zxf latest.tgz -C ./tmp/latest/
./tmp/latest/mod/boot/lib/setup-x-cmd.sh
```
:::

:::li Verifique a instalação
Recarregue a configuração do shell:

```bash
source ~/.bashrc
x version
```
:::
::::

## Comparação

| Aspecto | Opção 1: deploy via SSH | Opção 2: pacote manual |
|--------|-------------------------|--------------------------|
| Pré-requisito | A máquina externa **tem** o x-cmd | A máquina externa **não precisa** do x-cmd |
| Rede | Exige SSH | Totalmente offline |
| Passos | Um comando | Baixar → Transferir → Extrair → Instalar |
| Caso de uso | Máquinas internas acessíveis via SSH | Ambientes totalmente isolados |

## Recursos disponíveis após a instalação

Os seguintes recursos funcionam totalmente offline:

::::ul
:::li Experiência de shell
Customização de [theme](/pt-br/mod/theme.md), completion inteligente com Tab, realce de sintaxe, histórico aprimorado, salto rápido entre diretórios
:::

:::li Ferramentas de arquivo e de sistema
Listagem de arquivos aprimorada ([ls](/pt-br/mod/ls.md)), operações de path ([path](/pt-br/mod/path.md)), visualização de processos ([ps](/pt-br/mod/ps.md)), uso de disco ([df](/pt-br/mod/df.md))
:::

:::li Ferramentas de desenvolvimento
Aprimoramentos do Git ([git](/pt-br/mod/git.md)), configuração do Git ([gitconfig](/pt-br/mod/gitconfig.md)), hooks do Git ([githook](/pt-br/mod/githook.md)), atalhos do Docker ([docker](/pt-br/mod/docker.md))
:::

:::li IA e LLM local
Suporte a frameworks de LLM local ([llmf](/pt-br/mod/llmf.md)) — chame modelos open source implantados localmente
:::
::::

:::warning Recursos limitados
Estes exigem acesso à internet:
- Instalação de pacotes ([env](/pt-br/mod/env.md), [install](/pt-br/mod/install.md))
:::

## Leitura complementar

- [Início rápido dos módulos](/pt-br/mod/get-started.md) — Aprenda sobre os módulos do x-cmd
- [Módulo theme](/pt-br/mod/theme.md) — Configure a aparência do terminal
- [Módulo LLMF](/pt-br/mod/llmf.md) — Suporte a frameworks de LLM local
