---
url: /pt-pt/mod/get-started.md
---

# O que é um mod (módulo) no x-cmd

No **X-CMD**, a funcionalidade é organizada em **módulos (mod)**. Cada módulo representa uma unidade funcional independente, com entradas e saídas relativamente bem definidas. Não precisas de preocupar-te com a lógica interna de implementação; basta usares um método de chamada direto. Por exemplo:

```bash
x path   # Abre a ferramenta TUI de gestão do PATH fornecida pelo X-CMD
x ip     # Obtém os endereços IP local e público
x ascii  # Mostra a tabela de codificação ASCII
```

Este design permite combinar módulos como "peças de construção" para montar rapidamente fluxos de trabalho que se ajustam ao que precisas.

---

**Humanos e agentes de IA podem invocar estes módulos através de uma única interface `x <mod>`. Este design é especialmente importante na era da IA:**

::::ul
:::li Uma linguagem partilhada entre humanos e IA
As ferramentas de CLI tradicionais variam muito em sintaxe e convenções de argumento — difíceis de memorizar para humanos, fáceis de errar para a IA.<br>
`x <mod>` oferece uma gramática unificada que humanos e agentes de IA entendem e usam — o mesmo comando pode ser escrito à mão ou gerado e executado pela IA, sem qualquer tradução.
:::

:::li Instalação automática a pedido, sem configuração manual
Agentes de IA precisam com frequência de ferramentas como jq, python ou ffmpeg para concluir tarefas. Se não estiverem instaladas, a tarefa fica bloqueada.<br>
Os módulos do X-CMD descarregam as ferramentas necessárias na primeira invocação — sem precisar de privilégios de root. A IA não precisa de descobrir "como instalar"; simplesmente funciona.
:::

:::li Consistência multiplataforma
O mesmo comando `x <mod>` comporta-se de forma idêntica em macOS, Linux e contentores.<br>
Para a IA, isso significa gerar o comando uma vez e executá-lo em qualquer lado — sem lógica específica de plataforma.
:::

:::li Tudo pronto para usar
Um único script de instalação desbloqueia mais de 100 módulos: chamadas de APIs de nuvem, gestão de pacotes, operações Git, processamento de dados e muito mais.<br>
Dá a um agente de IA uma máquina nova, instala o X-CMD e ele fica com um conjunto completo de ferramentas — sem precisares de instalar e configurar uma a uma.
:::
::::

## Classificação e funcionalidades dos módulos

Os módulos oferecidos pelo X-CMD podem ser divididos aproximadamente nas seguintes categorias:

::::ul
:::li Agentes de IA e grandes modelos
Invoca grandes modelos de uso corrente, motores de inferência locais ou executa agentes de IA para tarefas de programação diretamente da linha de comandos.

- **Agentes de IA**: [openclaw](/pt-pt/mod/openclaw), [claude](/pt-pt/mod/claude), [codex](/pt-pt/mod/codex)
- **Grandes modelos na nuvem**: [openai](/pt-pt/mod/openai), [gemini](/pt-pt/mod/gemini), [moonshot](/pt-pt/mod/moonshot)
- **Grandes modelos locais**: [llmf](/pt-pt/mod/llmf), [ollama](/pt-pt/mod/ollama), [whisper](/pt-pt/mod/whisper)
:::

:::li Funções básicas e encapsulamento
Estes módulos oferecem **funções básicas de shell/awk** que facilitam a escrita de scripts e o desenvolvimento do dia a dia.

- **Processamento de strings**: módulo [str](/pt-pt/mod/str)
- **Asserções de teste**: módulo [assert](/pt-pt/mod/assert)
:::

:::li Melhoramento de comandos do sistema
Aprimora e modifica ferramentas existentes do sistema para as tornar mais intuitivas e amigáveis.

- **Melhoramento de gestores de pacotes**: [apt](/pt-pt/mod/apt), [apk](/pt-pt/mod/apk), [dnf](/pt-pt/mod/dnf), [pacman](/pt-pt/mod/pacman), [brew](/pt-pt/mod/brew)
- **Melhoramento de ferramentas do sistema**: como [ps](/pt-pt/mod/ps), [id](/pt-pt/mod/id)
- **Compressão e descompressão**: [z/uz](/pt-pt/mod/zuz)
:::

:::li Download e melhoramento de ferramentas de linha de comandos
O X-CMD oferece um mecanismo unificado para obter e estender ferramentas existentes:

- **Aprimoramentos baseados em pkg**: como [jq](/pt-pt/mod/jq), [python](/pt-pt/mod/python), [ffmpeg](/pt-pt/mod/ffmpeg)
- **Aprimoramentos baseados em scripts oficiais**: como [asdf](/pt-pt/mod/asdf), [brew](/pt-pt/mod/brew)
:::

:::li Cliente leve de serviços em nuvem
Clientes leves implementados com shell/awk/curl para invocar rapidamente serviços em nuvem ou APIs.

- **Alojamento de código**: [GitHub](/pt-pt/mod/gh), [Gitee](/pt-pt/mod/gt), [GitLab](/pt-pt/mod/gl)
- **Serviços em nuvem**: [gddy](/pt-pt/mod/gddy) para GoDaddy, [bwh](/pt-pt/mod/bwh) para Bandwagon
- **Serviços SaaS/de dados**: [shodan](/pt-pt/mod/shodan), [hn](/pt-pt/mod/hn), [cht](/pt-pt/mod/cht), [tldr](/pt-pt/mod/tldr)
:::

:::li Módulos para desenvolvimento, testes e operações
Estes módulos são voltados para utilizadores profissionais e cobrem vários aspetos, da gestão do ambiente ao embelezamento do terminal:

- **Ferramentas de desenvolvimento**: [git](/pt-pt/mod/git), [gitconfig](/pt-pt/mod/gitconfig), [githook](/pt-pt/mod/githook)
- **Gestão do ambiente**: ferramentas de gestão de pacotes sem necessidade de privilégios [pkg](/pt-pt/pkg/), [env](/pt-pt/mod/env)
- **Operações e embelezamento**: módulos de tema do terminal para ambientes com vários servidores [theme](/pt-pt/mod/theme)
- **Ferramentas auxiliares**: [ascii](/pt-pt/mod/ascii)
:::
::::
