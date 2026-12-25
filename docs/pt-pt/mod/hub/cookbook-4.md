---
url: /pt-pt/mod/hub/cookbook-4.md
---

# x-cmd hub

Envia qualquer coisa e recebe um link direto em segundos. Funciona pela Web, pela CLI e pela API, e pode ser implantado na tua própria conta Cloudflare com um clique.

## Preencher uma lacuna no fluxo do desenvolvedor

> **Entra o "ficheiro permanente" do Git e o "armazenamento em massa" do S3 existe uma lacuna esquecida.**
>
> Código-fonte e imagens de contentor ficam organizados como deve ser, enquanto o conteúdo "efêmero" — artefactos de build, relatórios de teste, pacotes de demonstração descartáveis — fica sem endereço.
>
> O status quo está cheio de concessões: configurar políticas de IAM do S3 só para partilhar um log de 10KB é **over-engineering**; commitar saídas de build no Git é um **desastre operacional**; e depender de drives pessoais na nuvem ou de ferramentas de IM é um **beco sem saída para automação**.
>
> **O x-cmd hub preenche essa peça que faltava.** É um espaço de distribuição instantâneo feito para desenvolvedores, unindo a fiabilidade do armazenamento em nuvem com a velocidade de uma CLI local.

## Quatro cenários centrais: de "suficiente" a "profissional"

::::ul
:::li 01. Entrega: continua profissional, salta a "fricção do download"
**A dor:** enviar um pacote para um cliente. Anexo de e-mail é grande demais, e link de drive na nuvem de terceiros recebe o destinatário com paredes de anúncio, banners de cookie ou até um login forçado.

**A solução:** `x hub put app.zip --public`. O que tu entregas ao cliente é um link direto e limpo **no teu próprio domínio** — sem nada de poluição em volta, download com um clique. Tem suporte a proteção por palavra-passe e expiração automática, mantendo o processo de entrega realmente profissional.
:::

:::li 02. Demos: mostra, não só envia
**A dor:** enviar um ZIP de projeto significa que o destinatário tem de passar por "descarregar → descompactar → caçar o ficheiro de entrada → pré-visualizar localmente". Cada passo extra custa 20% do valor da tua entrega.

**A solução:** envia o ZIP e ele vira instantaneamente um site estático no ar. O x-cmd hub extrai sozinho e deteta o `index.html`. Um clique no link e o destinatário vê uma página funcionando — o caminho mais curto do protótipo para a demo.
:::

:::li 03. Colaboração: faz o Markdown realmente servir para "ler"
**A dor:** enviar ficheiros `.md` por e-mail ou Slack significa que o destinatário ou vê uma sopa de markup cru, ou precisa de descarregar o ficheiro e abrir num editor dedicado.

**A solução:** envia a anotação e ela é renderizada instantaneamente como uma página polida somente leitura, com diagramas Mermaid e reescrita de links relativos. O que se partilha é um **documento leve, navegável e interativo**, não um bloco de texto cru.
:::

:::li 04. Monitorização: torna a saída da automação "observável"
**A dor:** relatórios de teste e resultados de cobertura em HTML de execuções de CI/CD costumam ficar na máquina de build. Mesmo uma olhada rápida exige descobrir como tirá-los de lá.

**A solução:** acrescenta um `x hub put` no fim do script. Os relatórios são enviados automaticamente com um link permanente, e o console web mostra os registos de acesso em tempo real — se alguém realmente olhou e quantas vezes — fechando o ciclo de feedback de verdade.
:::
::::

## Dois motores: eficiência e controlo

::::ul
:::li 💻 A perspetiva do terminal (a eficiência)
O `x-cmd hub` é profundamente integrado ao conjunto de ferramentas do `x-cmd`, entregando uma experiência de uso rápida:

```bash
# Obter um link de partilha em segundos
$ x hub share --file <file_path>

# Enviar um ficheiro do cliente
$ x hub put <file_path>

# Ler direto um ficheiro de texto remoto, sem download
$ x hub cat path/to/log.txt
```
:::

:::li 🌐 A perspetiva da web (o plano de controlo)
Um console gráfico intuitivo dá uma visão global dos teus ativos na nuvem:

- **Painel de ativos**: gere todos os ficheiros enviados num único ecrã, em vez de garimpar o histórico do terminal atrás de URLs
- **Pré-visualização de conteúdo**: pré-visualize o Markdown renderizado online
- **Estatísticas de tráfego**: visão em tempo real dos cliques e do consumo de banda por link
:::
::::

## Roadmap: rumo a um repositório movido por IA

Não é só sobre armazenamento — o plano é injetar IA em cada byte do fluxo de trabalho do desenvolvedor:

- [ ] **Pesquisa semântica por IA**: pergunta em linguagem natural — "ache o relatório de teste da semana passada sobre o módulo de pagamento" — e a IA localiza o conteúdo
- [ ] **Edição online por IA**: aprimore, resume ou traduz Markdown e código direto na interface web
- [ ] **Motor de destaque de código**: suporte nativo de pré-visualização para todas as linguagens de programação do mainstream, não só Markdown

## Os teus dados ficam na tua infraestrutura

Construído sobre Cloudflare Workers + R2 + D1. Implanta direto na tua própria conta CF e usa o teu próprio domínio. **Custo zero de operação de servidor, controlo total sobre os teus dados.**

[Começa agora](https://hub.x-cmd.com) | [Vê no GitHub](https://github.com/x-cmd-hub/x-hub)
