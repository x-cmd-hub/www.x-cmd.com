---
url: /pt-pt/mod/claude/cookbook-8.md
---

# Ferramenta de gestão de sessões do Claude Code - revisão e limpeza interativa do histórico com o x claude session

Conforme o uso do Claude Code aumenta, um grande número de ficheiros de histórico de sessão se acumula localmente. Esses registos costumam estar cheios de dados sem valor, como sessões vazias, sessões temporárias com apenas uma frase de teste, e às vezes contêm informações sensíveis do projeto que não deveriam ser mantidas. Além disso, esses dados redundantes não só ocupam espaço como também tornam extremamente difícil usar o comando `resume` para retomar o trabalho, e confirmar e apagar esses ficheiros um a um na mão é tedioso demais.

Para resolver isso, o `x claude sess` oferece um conjunto completo de ferramentas que ajuda a rastrear o histórico rapidamente por meio de uma **interface interativa do FZF** e traz mecanismos de limpeza práticos para manter o teu ambiente de desenvolvimento limpo.

## Destaque: pré-visualização interativa com FZF

O `x claude sess` integra a aplicação de terminal FZF, permitindo navegar pelas conversas numa interface interativa e ver de forma intuitiva quando as sessões aconteceram, a quais projetos pertencem e o seu conteúdo resumido.

**Esta é a melhor ferramenta para revisar "O que o Claude mudou na minha última semana?"**

![1](/pt-pt/image/mod/claude.6_1.webp)

Executa o comando a seguir para iniciar:

```bash
x claude sess
```

Além disso, depois de encontrar a sessão desejada, basta selecioná-la e pressionar Enter para abrir o menu de ações. Tu podes executar rapidamente as operações a seguir sem decorar parâmetros de comando complicados:

![2](/pt-pt/image/mod/claude.6_2.webp)

- Retomar conversa: restaura o contexto diretamente e continua as tarefas inacabadas.
- Ver detalhes: lê o conteúdo completo da sessão em modo de ecrã cheia.
- Excluir sessão: limpa diretamente esta sessão inútil ou com erro.

## Mantém tudo em ordem: limpeza de sessões

Quando muitas sessões antigas passam a atrapalhar a eficiência do trabalho, uma limpeza regular é necessária. O `x claude sess rm` oferece uma funcionalidade de exclusão segura e flexível.

### 1. Pré-visualização segura (dry run)

Antes de executar a exclusão, é recomendável ver primeiro o que será apagado, para evitar a exclusão acidental de registos importantes:

```bash
# Apenas mostrar as sessões que serão excluídas, sem executar a operação real
x claude sess rm --dry-run <session_id>
```

![3](/pt-pt/image/mod/claude.6_3.webp)

### 2. Exclusão em lote

Permite excluir vários session IDs indicados de uma vez, limpando rapidamente as sessões inúteis:

```bash
x claude sess rm <session_id_1> <session_id_2> <session_id_3>
```

## Perguntas frequentes (FAQ)

### Q1: Posso ver todo o histórico do Claude Code sem entrar em diretórios de projeto específicos?

Sim. Com `x claude sess ls -a` é possível listar as sessões históricas de todos os caminhos de projeto desta máquina. Da mesma forma, no modo interativo do FZF, os índices globais costumam ser carregados (dependendo da configuração), o que permite procurar contexto entre projetos.

### Q2: Como ver o conteúdo completo de uma sessão antiga sem excluí-la?

Se tu não precisas de pesquisa interativa e só queres imprimir rapidamente o conteúdo de uma sessão (por exemplo, para copiar para um documento), pode usar os comandos `cat` ou `preview`:

- `x claude sess preview <session_id>`: exibe o fluxo da conversa de forma concisa e legível (o que o User pediu, o que o Assistant respondeu), adequado para uma revisão rápida.
- `x claude sess cat <session_id>`: imprime os dados da conversa em formato TSV/JSON, adequado a processamentos secundários (como contar o uso de tokens ou analisar padrões de prompt).
