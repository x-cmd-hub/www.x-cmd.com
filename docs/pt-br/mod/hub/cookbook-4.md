---
url: /pt-br/mod/hub/cookbook-4.md
---

# x-cmd hub

Envie qualquer coisa e receba um link direto em segundos. Funciona pela Web, pela CLI e pela API, e pode ser implantado na sua própria conta Cloudflare com um clique.

## Preenchendo uma lacuna no fluxo do desenvolvedor

> **Entre o "arquivo permanente" do Git e o "armazenamento em massa" do S3 existe uma lacuna esquecida.**
>
> Código-fonte e imagens de contêiner ficam organizados como deve ser, enquanto o conteúdo "efêmero" — artefatos de build, relatórios de teste, pacotes de demonstração descartáveis — fica sem endereço.
>
> O status quo está cheio de concessões: configurar políticas de IAM do S3 só para compartilhar um log de 10KB é **over-engineering**; commitar saídas de build no Git é um **desastre operacional**; e depender de drives pessoais na nuvem ou de ferramentas de IM é um **beco sem saída para automação**.
>
> **O x-cmd hub preenche essa peça que faltava.** É um espaço de distribuição instantâneo feito para desenvolvedores, unindo a confiabilidade do armazenamento em nuvem com a velocidade de uma CLI local.

## Quatro cenários centrais: de "suficiente" a "profissional"

::::ul
:::li 01. Entrega: continue profissional, pule a "fricção do download"
**A dor:** enviar um pacote para um cliente. Anexo de e-mail é grande demais, e link de drive na nuvem de terceiros recebe o destinatário com paredes de anúncio, banners de cookie ou até um login forçado.

**A solução:** `x hub put app.zip --public`. O que você entrega ao cliente é um link direto e limpo **no seu próprio domínio** — sem nada de poluição em volta, download com um clique. Suporta proteção por senha e expiração automática, mantendo o processo de entrega realmente profissional.
:::

:::li 02. Demos: mostre, não só envie
**A dor:** enviar um ZIP de projeto significa que o destinatário tem que passar por "baixar → descompactar → caçar o arquivo de entrada → pré-visualizar localmente". Cada passo extra custa 20% do valor da sua entrega.

**A solução:** envie o ZIP e ele vira instantaneamente um site estático no ar. O x-cmd hub extrai sozinho e detecta o `index.html`. Um clique no link e o destinatário vê uma página funcionando — o caminho mais curto do protótipo para a demo.
:::

:::li 03. Colaboração: faça o Markdown realmente servir para "ler"
**A dor:** enviar arquivos `.md` por e-mail ou Slack significa que o destinatário ou vê uma sopa de markup cru, ou precisa baixar o arquivo e abrir em um editor dedicado.

**A solução:** envie a anotação e ela é renderizada instantaneamente como uma página polida somente leitura, com diagramas Mermaid e reescrita de links relativos. O que se compartilha é um **documento leve, navegável e interativo**, não um bloco de texto cru.
:::

:::li 04. Monitoramento: torne a saída da automação "observável"
**A dor:** relatórios de teste e resultados de cobertura em HTML de execuções de CI/CD costumam ficar na máquina de build. Mesmo uma olhada rápida exige descobrir como tirá-los de lá.

**A solução:** acrescente um `x hub put` no fim do script. Os relatórios são enviados automaticamente com um link permanente, e o console web mostra os registros de acesso em tempo real — se alguém realmente olhou e quantas vezes — fechando o ciclo de feedback de verdade.
:::
::::

## Dois motores: eficiência e controle

::::ul
:::li 💻 A perspectiva do terminal (a eficiência)
O `x-cmd hub` é profundamente integrado ao conjunto de ferramentas do `x-cmd`, entregando uma experiência de uso rápida:

```bash
# Obter um link de compartilhamento em segundos
$ x hub share --file <file_path>

# Enviar um arquivo do cliente
$ x hub put <file_path>

# Ler direto um arquivo de texto remoto, sem download
$ x hub cat path/to/log.txt
```
:::

:::li 🌐 A perspectiva da web (o plano de controle)
Um console gráfico intuitivo dá uma visão global dos seus ativos na nuvem:

- **Painel de ativos**: gerencie todos os arquivos enviados em uma única tela, em vez de garimpar o histórico do terminal atrás de URLs
- **Pré-visualização de conteúdo**: pré-visualize o Markdown renderizado online
- **Estatísticas de tráfego**: visão em tempo real dos cliques e do consumo de banda por link
:::
::::

## Roadmap: rumo a um repositório movido por IA

Não é só sobre armazenamento — o plano é injetar IA em cada byte do fluxo de trabalho do desenvolvedor:

- [ ] **Busca semântica por IA**: pergunte em linguagem natural — "ache o relatório de teste da semana passada sobre o módulo de pagamento" — e a IA localiza o conteúdo
- [ ] **Edição online por IA**: aprimore, resuma ou traduza Markdown e código direto na interface web
- [ ] **Motor de destaque de código**: suporte nativo de pré-visualização para todas as linguagens de programação do mainstream, não só Markdown

## Os seus dados ficam na sua infraestrutura

Construído sobre Cloudflare Workers + R2 + D1. Implante direto na sua própria conta CF e use o seu próprio domínio. **Custo zero de operação de servidor, controle total sobre os seus dados.**

[Comece agora](https://hub.x-cmd.com) | [Veja no GitHub](https://github.com/x-cmd-hub/x-hub)
