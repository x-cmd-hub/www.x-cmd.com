---
url: /pt-br/mod/get-started.md
---

# O que é um mod (módulo) no x-cmd

No **X-CMD**, a funcionalidade é organizada em **módulos (mod)**. Cada módulo representa uma unidade funcional independente, com entrada e saída relativamente bem definidas. Você não precisa se preocupar com a lógica interna de implementação; basta usar um método de chamada direto. Por exemplo:

```bash
x path   # Abre a ferramenta TUI de gerenciamento do PATH fornecida pelo X-CMD
x ip     # Obtém os endereços IP local e público
x ascii  # Mostra a tabela de codificação ASCII
```

Esse design permite combinar módulos como "peças de construção" para montar rapidamente fluxos de trabalho que combinem com o que você precisa.

---

**Humanos e agentes de IA podem invocar esses módulos por meio de uma única interface `x <mod>`. Esse design é especialmente importante na era da IA:**

::::ul
:::li Uma linguagem compartilhada entre humanos e IA
As ferramentas de CLI tradicionais variam muito em sintaxe e convenções de argumento — difíceis de memorizar para humanos, fáceis de errar para a IA.<br>
`x <mod>` oferece uma gramática unificada que humanos e agentes de IA entendem e usam — o mesmo comando pode ser digitado à mão ou gerado e executado pela IA, sem tradução alguma.
:::

:::li Instalação automática sob demanda, sem configuração manual
Agentes de IA precisam com frequência de ferramentas como jq, python ou ffmpeg para concluir tarefas. Se não estiverem instaladas, a tarefa trava.<br>
Os módulos do X-CMD baixam as ferramentas necessárias na primeira invocação — sem precisar de privilégios de root. A IA não precisa descobrir "como instalar"; simplesmente funciona.
:::

:::li Consistência multiplataforma
O mesmo comando `x <mod>` se comporta de forma idêntica em macOS, Linux e contêineres.<br>
Para a IA, isso significa gerar o comando uma vez e executá-lo em qualquer lugar — sem lógica específica de plataforma.
:::

:::li Tudo pronto para usar
Um único script de instalação libera mais de 100 módulos: chamadas de APIs de nuvem, gestão de pacotes, operações Git, processamento de dados e muito mais.<br>
Dê a um agente de IA uma máquina nova, instale o X-CMD e ele tem um conjunto completo de ferramentas — sem precisar instalar e configurar uma a uma.
:::
::::

## Classificação e funcionalidades dos módulos

Os módulos oferecidos pelo X-CMD podem ser divididos aproximadamente nas seguintes categorias:

::::ul
:::li Agentes de IA e grandes modelos
Invoque grandes modelos do mainstream, motores de inferência locais ou execute agentes de IA para tarefas de programação direto da linha de comando.

- **Agentes de IA**: [openclaw](/pt-br/mod/openclaw), [claude](/pt-br/mod/claude), [codex](/pt-br/mod/codex)
- **Grandes modelos na nuvem**: [openai](/pt-br/mod/openai), [gemini](/pt-br/mod/gemini), [moonshot](/pt-br/mod/moonshot)
- **Grandes modelos locais**: [llmf](/pt-br/mod/llmf), [ollama](/pt-br/mod/ollama), [whisper](/pt-br/mod/whisper)
:::

:::li Funções básicas e encapsulamento
Estes módulos oferecem **funções básicas de shell/awk** que facilitam a escrita de scripts e o desenvolvimento do dia a dia.

- **Processamento de strings**: módulo [str](/pt-br/mod/str)
- **Asserções de teste**: módulo [assert](/pt-br/mod/assert)
:::

:::li Aprimoramento de comandos do sistema
Aprimore e modifique ferramentas existentes do sistema para torná-las mais intuitivas e amigáveis.

- **Aprimoramento de gerenciadores de pacotes**: [apt](/pt-br/mod/apt), [apk](/pt-br/mod/apk), [dnf](/pt-br/mod/dnf), [pacman](/pt-br/mod/pacman), [brew](/pt-br/mod/brew)
- **Aprimoramento de ferramentas do sistema**: como [ps](/pt-br/mod/ps), [id](/pt-br/mod/id)
- **Compressão e descompressão**: [z/uz](/pt-br/mod/zuz)
:::

:::li Download e aprimoramento de ferramentas de linha de comando
O X-CMD oferece um mecanismo unificado para obter e estender ferramentas existentes:

- **Aprimoramentos baseados em pkg**: como [jq](/pt-br/mod/jq), [python](/pt-br/mod/python), [ffmpeg](/pt-br/mod/ffmpeg)
- **Aprimoramentos baseados em scripts oficiais**: como [asdf](/pt-br/mod/asdf), [brew](/pt-br/mod/brew)
:::

:::li Cliente leve de serviços em nuvem
Clientes leves implementados com shell/awk/curl para invocar rapidamente serviços em nuvem ou APIs.

- **Hospedagem de código**: [GitHub](/pt-br/mod/gh), [Gitee](/pt-br/mod/gt), [GitLab](/pt-br/mod/gl)
- **Serviços em nuvem**: [gddy](/pt-br/mod/gddy) para GoDaddy, [bwh](/pt-br/mod/bwh) para Bandwagon
- **Serviços SaaS/de dados**: [shodan](/pt-br/mod/shodan), [hn](/pt-br/mod/hn), [cht](/pt-br/mod/cht), [tldr](/pt-br/mod/tldr)
:::

:::li Módulos para desenvolvimento, testes e operações
Estes módulos são voltados a usuários profissionais e cobrem vários aspectos, do gerenciamento de ambiente à beleza do terminal:

- **Ferramentas de desenvolvimento**: [git](/pt-br/mod/git), [gitconfig](/pt-br/mod/gitconfig), [githook](/pt-br/mod/githook)
- **Gerenciamento de ambiente**: ferramentas de gestão de pacotes sem privilégios [pkg](/pt-br/pkg/), [env](/pt-br/mod/env)
- **Operações e embelezamento**: módulos de tema do terminal para ambientes com vários servidores [theme](/pt-br/mod/theme)
- **Ferramentas auxiliares**: [ascii](/pt-br/mod/ascii)
:::
::::
