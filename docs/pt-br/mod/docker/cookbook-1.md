---
url: /pt-br/mod/docker/cookbook-1.md
---

# Guia de uso do x docker: interação no terminal + GUI, eficiência completa no gerenciamento de contêineres

Nos fluxos modernos de desenvolvimento e operações, o Docker é um dos componentes centrais de infraestrutura. Para melhorar a eficiência e a legibilidade das operações do dia a dia, o comando `x docker` encapsula os comandos nativos do Docker, oferecendo uma experiência de uso mais unificada, interativa e adaptável a vários cenários.

Este guia detalha quatro comandos centrais do `x docker`:

* `x docker ps`: lista os contêineres em execução
* `x docker images`: mostra as imagens baixadas
* `x docker fz`: filtra e opera contêineres ou imagens por uma interface interativa
* `x docker lz`: monitora o estado dos contêineres e a saída de logs em uma visão estruturada

Combinados com os cenários de uso, os recursos de interação e a filosofia de design, eles ajudam a ganhar eficiência e reduzir custo no gerenciamento diário de contêineres Docker — seja você desenvolvedor, testador ou pessoa de operações, todo mundo se beneficia.

Para reduzir a digitação repetitiva e melhorar a eficiência, o `x docker` oferece o alias padrão `xd` e suporte a completion de comandos. Pressione Tab no terminal interativo para completar subcomandos e parâmetros rapidinho, aliviando o peso da memória. Nos exemplos a seguir, usamos o alias abreviado `xd` para explicar, o que ajuda a entender de forma mais intuitiva o papel e a coordenação de cada comando.

## 1. Comandos de consulta de informação: `xd ps` e `xd images`

Esses dois comandos são as operações básicas mais usadas por quem trabalha com Docker. No `x docker`, eles não só mantêm o significado original, como também trocam o modo de exibição automaticamente conforme o ambiente do terminal: se o terminal suportar uma interface interativa (como um TTY), mostram as informações de contêineres ou imagens em forma de TUI; se estiverem em um script ou em um ambiente de texto simples, caem automaticamente para uma saída de CLI estruturada, compatível com tarefas automatizadas.

### `xd ps`

![1](/pt-br/image/mod/docker.1_1.webp)

Função: lista os contêineres em execução no sistema.

Recursos (modo interativo):

* Permite rolar para cima e para baixo para navegar na lista de contêineres;
* Mostra informações-chave como nome do contêiner, imagem, status e portas;
* Busca difusa rápida, com entrada na visão de detalhes do contêiner;
* Abre o menu de operações para executar exec, stop, inspect e outras ações.

### `xd images`

![2](/pt-br/image/mod/docker.1_2.webp)

Função: lista todas as imagens Docker locais do host atual.

Recursos (modo interativo):

* Image ID, repositório, tag e tamanho de relance;
* Suporta busca rápida e comparação de tamanho e versão das imagens;
* Suporta entrar na interface de detalhes da imagem ou no menu de operações para executar delete, run e outras ações.

### Exemplos de cenário

* Quando você precisa localizar rápido o status de um contêiner de serviço;
* Antes da limpeza em lote de imagens não usadas, para confirmar o que vai sair;
* Manter um comportamento de saída consistente em CI/CD, depuração remota e outros ambientes sem interface gráfica.

Esse mecanismo de adaptação automática reflete um dos conceitos centrais do `x docker`: **trocar automaticamente entre o modo interativo e o modo de texto simples conforme o ambiente, equilibrando a operação humana e a automação por scripts.**

## 2. Comando interativo central: `xd fz`

O `xd fz` é o comando mais interativo e eficiente do conjunto `x docker`. Baseado em uma interface TUI implementada com `fzf`, ele integra o gerenciamento de imagens e contêineres, oferecendo navegação unificada, busca difusa, pré-visualização e execução de operações. É a ferramenta principal para o uso diário de alta frequência.

### Visão geral dos recursos

* 📦 Suporta alternar entre a visão de imagens e a de contêineres (teclas de atalho: `tab` ou `ctrl-s`);
* 🔍 Pré-visualização em tempo real da saída de `docker inspect` do item selecionado (suporta quebra de linha, zoom e ocultar);
* ⌨️ Teclas de atalho ricas, com suporte a busca difusa e operações rápidas;
* 📜 O menu de operações inclui: entrar no contêiner, ver logs, deletar imagem, rodar contêiner etc.

### Referência de teclas de atalho

| Atalho | Descrição da função |
|----------|---------------------|
| `tab`/`ctrl-s` | Alternar entre a visão de contêineres e a de imagens |
| `enter` | Abrir o menu de operações |
| `ctrl-w` | Alternar a quebra de linha da janela de pré-visualização |
| `ctrl-r` | Alternar o tamanho da janela de pré-visualização ou ocultá-la |
| `↑ / ↓` | Selecionar para cima/baixo |

### Uso

```bash
x docker fz
```

![3](/pt-br/image/mod/docker.1_3.webp)

Por padrão entra na visão de contêineres; é possível trocar para a visão de imagens pelo atalho `ctrl-s`.

![4](/pt-br/image/mod/docker.1_4.webp)

### Cenários de uso recomendados

* Ao gerenciar muitos contêineres e imagens, localizar rápido o recurso desejado;
* Quando você não lembra o ID do contêiner, mas lembra do nome ou da porta;
* Quer completar operações de start, stop e delete direto na linha de comando, sem sair da interface;
* Precisa ver os detalhes do contêiner ou os metadados da imagem para decidir sobre atualizações.

### Por que escolher?

Comparado ao `xd ps` ou ao `xd images`, o `fz` oferece uma experiência interativa mais completa, capaz de completar mais operações do dia a dia sem depender de GUI — o que o torna indicado para usuários intermediários e avançados.


## 3. GUI no terminal: `xd lz`

O `xd lz` chama o comando [lazydocker](https://github.com/jesseduffield/lazydocker). O Lazydocker é uma ferramenta gráfica completa de terminal para gerenciar recursos do Docker como contêineres, imagens, redes e volumes.

Como executar:

```bash
xd lz
```

Equivale a rodar direto:

```bash
lazydocker
```

![5](/pt-br/image/mod/docker.1_5.webp)

### Recursos

* Exibição em tela dividida de contêineres, imagens, redes, logs e outros módulos;
* Suporta ver logs, monitorar status e analisar recursos;
* Operações intuitivas, adequadas para iniciantes e para quem está acostumado com interfaces gráficas.

### Cenários de uso

* Observar os logs de execução dos contêineres ou o uso de recursos;
* Depurar problemas de rede dos contêineres;
* Cenários de monitoramento completo de recursos em múltiplos módulos.

A diferença para o `xd fz` é que o `lz` enfatiza mais a "observação contínua" e a "visão de stack completa", o que o torna indicado para quem precisa de um feedback de status mais abrangente.


## 4. Resumo: como coordenar o uso de cada comando?

O `x docker` oferece uma cobertura completa, da linha de comando à interface interativa e à interface gráfica. Escolha com flexibility conforme a necessidade e o ambiente do terminal:

| Comando | Propósito principal | Cenário recomendado |
|---------|-------------|---------------------|
| `x docker ps` | Ver o status dos contêineres | Obter rápido os contêineres em execução, usar em scripts |
| `x docker images` | Ver as imagens locais | Limpeza de imagens, comparação de versões, filtro por texto |
| `x docker fz` | Gerenciamento interativo e eficiente de recursos | Ferramenta principal do dia a dia, indicada para quem usa muito contêiner |
| `x docker lz` | Visualização e gerenciamento por GUI | Observação de logs, diagnóstico de status, agendamento visual de recursos |

Recomendações de fluxo de trabalho prático:

* Operações interativas do dia a dia: use a interface interativa do `x docker fz` para navegar e gerenciar recursos de contêiner rapidamente.
* Consultas em lote e tarefas de limpeza em scripts: use o `x docker ps/images` para processamento automatizado.
* Cenários de monitoramento de status e análise de logs: use o `x docker lz` para ver rápido o status de execução e os logs dos contêineres, o que aumenta a eficiência do diagnóstico.


Com o conjunto do `x docker`, não só melhoramos a eficiência do gerenciamento de recursos de contêiner, como também unificamos os pontos de entrada das operações e aprimoramos a experiência de interação no terminal. Esse também é o objetivo central do `x-cmd`: **fazer mais com menos comandos; manter uma experiência de operação consistente em mais ambientes.**
