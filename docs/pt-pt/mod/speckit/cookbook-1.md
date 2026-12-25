---
url: /pt-pt/mod/speckit/cookbook-1.md
---

# x speckit: Deixa as especificações conduzirem a IA e constrói software de alta qualidade com eficiência

O Spec kit é um kit de código aberto criado para ajudar desenvolvedores a construir software de alta qualidade mais rápido, por meio da metodologia "Spec-Driven Development" (SDD). Nos modelos de desenvolvimento tradicionais, o código é o núcleo, enquanto as especificações muitas vezes ficam de lado depois que a codificação começa. O Spec kit muda essa situação ao elevar as "especificações" a artefactos centrais executáveis, que podem gerar diretamente implementações funcionais. Isso permite que os desenvolvedores se concentrem mais em cenários de produto e resultados previsíveis, em vez de escrever cada linha de código do zero.

O x speckit é uma camada de melhoramento inteligente para o Spec kit. Ele deteta automaticamente se tu já tens o Spec kit instalado e, caso não tenha, descarrega e instala automaticamente de acordo com o ambiente do teu sistema.

## Inicializar o projeto

Para criar um novo projeto, executa o comando `init`:

```bash
x speckit init <project_name>
```

Substitui `<project_name>` pelo nome do teu projeto e o Spec kit vai guiá-lo a selecionar os AI Agents. Alternativamente, tu podes omitir o nome do projeto para inicializar o projeto direto no diretório atual:

```bash
x speckit init
```

Depois da inicialização do projeto, diretórios como `.specify/`, `templates/`, `specs/`, `scripts/` e os templates relacionados são gerados. Esses templates injetam automaticamente um conjunto de comandos slash `/speckit.*` para uso das ferramentas de IA.

## Interagir com o AI Agent

Depois de iniciar o AI Agent no diretório do projeto, tu podes guiar as ferramentas de IA para o desenvolvimento orientado por especificações por meio dos comandos `/speckit.*`.

### Definir as regras do projeto

Este é o ponto de partida de todo o processo, usado para definir princípios e restrições globais e inegociáveis para o projeto.

- **Comando**: `/speckit.constitution`
- **Propósito**: definir as "leis" dentro do escopo do projeto — princípios inegociáveis que o LLM deve seguir em quaisquer circunstâncias. Por exemplo, limitações da stack tecnológica, gestão de dependências, formatos de ficheiro etc.
- **Exemplo de prompt**:

    ```bash
    /speckit.constitution Este é um site de blog pessoal que deve continuar leve e rápido.
    Todo o conteúdo dos artigos deve ser escrito em formato Markdown.
    A configuração ou os metadados do site (como tags e categorias) devem ser guardados em formato JSON.
    Frameworks front-end grandes (como React e Vue) não devem ser introduzidos; prefira HTML, CSS e JavaScript nativos.
    ```

- **Saída**: gera um ficheiro `constitution.md` no diretório `.specify/memory/` contendo o conjunto de princípios centrais.

### Fornecer os requisitos do projeto

Com base na constitution, começamos a descrever em detalhe os requisitos funcionais do projeto.

- **Comando**: `/speckit.specify`
- **Propósito**: com base na descrição em linguagem natural fornecida pelo utilizador, gerar um documento de especificação estruturado contendo histórias de utilizador, requisitos funcionais, critérios de sucesso etc. Este documento foca inteiramente na funcionalidade, sem envolver a implementação técnica.
- **Exemplo de prompt**:

    ```bash
    /speckit.specify Quero criar um site de blog pessoal.
    A página inicial deve mostrar os 10 artigos mais recentes em forma de lista, com cada artigo exibindo título, resumo e data de publicação.
    Os artigos precisam suportar a funcionalidade de tags para facilitar a categorização e o filtro.
    O estilo de design deve ser limpo e moderno, usando um tema claro, priorizando a experiência de leitura.
    Clicar nos títulos dos artigos deve levar à página de texto completo, com recomendações de artigos relacionados com as mesmas tags exibidas no rodapé da página.
    ```

- **Saída**: gera o ficheiro `spec.md` como base central de todas as etapas seguintes; também cria o ficheiro `checklists/requirements.md`.

### Definir os detalhes técnicos

Quando os requisitos funcionais estão claros, os detalhes da implementação técnica podem ser planeados.

- **Comando**: `/speckit.plan`
- **Propósito**: com base no `spec.md` e na direção técnica fornecida pelo utilizador, gerar um plano técnico detalhado. Isso inclui escolha de tecnologia, estrutura de ficheiros, modelos de dados, contratos de API etc.
- **Exemplo de prompt**:

    ```bash
    /speckit.plan Vamos usar um script simples em Node.js para construir este site estático.
    Os artigos serão guardados como ficheiros Markdown no diretório `content/posts/`.
    Escreva dez artigos em torno da direção de análise do código-fonte do projeto yazi, para testes.
    O script de build precisa ler os ficheiros Markdown e convertê-los em HTML.
    Os ficheiros estáticos gerados (HTML, CSS, JS) serão gravados no diretório `dist/` para deploy direto.
    ```

- **Saída**: gera `plan.md`, `research.md`, `data-model.md` e `contracts/README.md`, detalhando especificamente o plano de implementação técnica.

### Gerar as tarefas

Quebre o grande blueprint em tarefas específicas que o LLM possa executar passo a passo.

- **Comando**: `/speckit.tasks`
- **Propósito**: sintetizar todas as informações de `constitution`, `spec.md` e `plan.md` para gerar uma lista de tarefas ordenada e executável. Esse é o conjunto de instruções direto para o LLM implementar o projeto.
- **Saída**: gera o ficheiro `tasks.md`, em que as tarefas são agrupadas e ordenadas por história de utilizador para garantir uma implementação lógica.

### Implementação

Todas as preparações estão completas; agora começa a implementação final do código.

- **Comando**: `/speckit.implement`
- **Propósito**: instruir o LLM a seguir estritamente a lista de tarefas em `tasks.md`, gerando e modificando o código passo a passo para concluir o projeto inteiro.
- **Saída**: os ficheiros de código-fonte do projeto.
