---
url: /pt-pt/mod/agent/stat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> stat

[Experimental] Extrai estatísticas de custo e eficiência por turno dos logs de sessão de agentes de IA


::: tip ⚠️ Funcionalidade experimental
O nome do comando, a estrutura de subcomandos e o formato dos campos de saída podem mudar em versões futuras — não uses em scripts de produção.

Os comentários são bem-vindos em https://github.com/x-cmd/x-cmd
:::

::: tip O stat extrai estatísticas estruturadas por turno dos logs de sessão de agentes de IA para contabilidade de custos e avaliação de eficiência.
Um turno = desde o envio de uma mensagem pelo utilizador até a IA completar toda a resposta (incluindo ciclos de chamadas de ferramentas).

Cada turno gera 12 campos: contagem de tokens de entrada/saída/raciocínio/cache, número de chamadas de API, tempo de espera do utilizador, human_ratio, human_message (texto da entrada humana, âncora semântica para agrupamento por tipo de tarefa), etc.
:::

::: tip Escolhe o formato de saída conforme o público:
text   legível por humanos: resumo + utilização por modelo + turnos referenciados + anomalias + destaques (predefinição)

  brief  humano, compacto: resumo num ecrã + anomalias rotuladas + tendências, para janelas de terminal/chat

  tsv    para agentes de IA: cabeçalho + separado por tabulações, todos os campos por turno, para awk/Excel

  json   para agentes de IA: array JSON, todos os campos por turno, para jq/scripts
:::

::: tip Duas formas de localizar uma sessão (mutuamente exclusivas):
&lt;file&gt;          indica diretamente o caminho do ficheiro JSONL

  --session-id    indica o UUID da sessão, resolvido automaticamente em ~/.claude/projects/

                  procura primeiro o projeto derivado do cwd e depois todos os projetos
:::

::: tip
As estimativas de custo são em CNY. A tabela de preços integrada abrange os principais modelos Claude / DeepSeek / GLM / MiniMax.
:::

::: tip O subcomando cross fornece estatísticas entre sessões — analisa vários JSONL de sessões de uma só vez e emite dados por turno.
Adiciona uma coluna session_id (para rastreabilidade) além das colunas do parse; suporta apenas tsv / json (sem text / brief).

Os agentes de IA consomem a saída tsv, classificam por tarefa através de human_message e depois agregam com awk.

Seleção de sessões: --session-id id1,id2,... (sessões específicas) ou --all (todas as sessões, com filtros opcionais --since / --until / --project).
:::

::: tip
O subcomando pricing mostra a tabela de preços integrada dos modelos (CNY/milhão de tokens). Os agentes de IA chamam pricing para obter os preços unitários e depois multiplicam-nos pelos dados de tokens do cross para estimar custos.
:::


## Exemplos

Exemplo: analisar uma sessão Claude Code por UUID (relatório legível por humanos)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

Exemplo: analisar um ficheiro JSONL por caminho

```sh
x agent stat parse claude ~/.claude/projects/-Users-me-proj/session.jsonl
```

Exemplo: resumo compacto para usar como contexto do agente de IA

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

Exemplo: exportar TSV para processamento com Excel/awk

```sh
x agent stat parse claude --session-id <uuid> --format tsv > stats.tsv
```

Exemplo: mostrar todos os turnos (predefinição: apenas os referenciados)

```sh
x agent stat parse claude --session-id <uuid> --all
```

Exemplo: estatísticas entre sessões — todos os turnos dos últimos 30 dias em TSV; o agente de IA agrupa por human_message para agregação por tarefa

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

Exemplo: estatísticas entre sessões — especificar vários UUIDs de sessões, saída JSON

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

Exemplo: estatísticas entre sessões — filtrar por projeto, agregar por modelo com awk

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --format tsv | tail -n +2 | awk -F'\t' '{input[$2]+=$3; output[$2]+=$4} END{for(m in input) printf "%s\t%d\t%d\n",m,input[m],output[m]}'
```

Exemplo: mostrar a tabela de preços integrada dos modelos (CNY/milhão de tokens) para cálculo de custos pelo agente de IA

```sh
x agent stat pricing --format tsv
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x agent stat parse](#x-agent-stat-parse) | Analisar o log de sessão do agente de IA e extrair estatísticas por turno |
| [x agent stat cross](#x-agent-stat-cross) | Estatísticas entre sessões — analisa várias sessões do Claude Code num único fluxo de dados por turno com uma coluna session_id, para agregação por tarefa do agente de IA através de human_message |
| [x agent stat pricing](#x-agent-stat-pricing) | Mostrar a tabela de preços integrada dos modelos (CNY/milhão de tokens) para cálculo de custos entre sessões do agente de IA |


### x agent stat parse

Analisar o log de sessão do agente de IA e extrair estatísticas por turno


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x agent stat parse claude](#x-agent-stat-parse-claude) | Analisar o ficheiro JSONL de sessão do Claude Code |


### x agent stat parse claude

Analisar o ficheiro JSONL de sessão do Claude Code


- **Exemplos**:

Exemplo: analisar por UUID (o mais comum, localiza o ficheiro automaticamente)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

Exemplo: analisar por caminho do ficheiro

```sh
x agent stat parse claude ./session.jsonl
```

Exemplo: resumo compacto para consumo por IA

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

Exemplo: saída JSON + jq para extrair os modelos por turno

```sh
x agent stat parse claude --session-id <uuid> --format json | jq '.[].model'
```

Exemplo: análise incremental (ignorar o primeiro 1 MB)

```sh
x agent stat parse claude --session-id <uuid> --offset 1048576
```

Exemplo: mostrar todos os turnos (incl. housekeeping)

```sh
x agent stat parse claude --session-id <uuid> --all
```

Exemplo: ocultar entradas humanas (código, segredos etc.) ao partilhar/exportar a saída

```sh
x agent stat parse claude --session-id <uuid> --format tsv --no-human-message
```

- **Utilização**:

```sh
x agent stat parse claude [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro JSONL de sessão do Claude Code (alternativa a --session-id) |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--session-id` |  | UUID de sessão do Claude Code, resolvido automaticamente em ~/.claude/projects/ (alternativa a &lt;file&gt;) |
| `--offset` |  | Deslocamento em bytes para análise incremental (ignorar os bytes já processados) |
| `--format` |  | Formato de saída |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--all` | Mostrar todos os turnos na tabela de detalhes (predefinição: apenas os referenciados por anomalias/destaques) |
| `--no-human-message` | Suprimir o campo human_message (célula tsv vazia, json null; estrutura de colunas/campos inalterada). Usa ao partilhar/exportar a saída — as entradas humanas podem conter código, segredos ou texto de negócio. |


### x agent stat cross

Estatísticas entre sessões — analisa várias sessões do Claude Code num único fluxo de dados por turno com uma coluna session_id, para agregação por tarefa do agente de IA através de human_message


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x agent stat cross claude](#x-agent-stat-cross-claude) | Analisar vários ficheiros JSONL de sessões do Claude Code, gerar estatísticas por turno com session_id. Apenas formatos tsv / json (sem relatório legível por humanos); concebido para consumo por agentes de IA. |


### x agent stat cross claude

Analisar vários ficheiros JSONL de sessões do Claude Code, gerar estatísticas por turno com session_id. Apenas formatos tsv / json (sem relatório legível por humanos); concebido para consumo por agentes de IA.


- **Exemplos**:

Exemplo: todos os turnos dos últimos 30 dias em TSV; o agente de IA agrupa por human_message para agregação por tarefa

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

Exemplo: várias sessões em JSON

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

Exemplo: filtrar por projeto + tempo

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --since 1778700000 --format tsv
```

Exemplo: ocultar entradas humanas ao partilhar a saída

```sh
x agent stat cross claude --all --format tsv --no-human-message
```

- **Utilização**:

```sh
x agent stat cross claude [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--session-id` |  | UUIDs de sessão separados por vírgulas (alternativa a --all) |
| `--since` |  | Segundos desde a época Unix; apenas sessões com o primeiro timestamp &gt;= este valor (requer --all) |
| `--until` |  | Segundos desde a época Unix; apenas sessões com o primeiro timestamp &lt; este valor (requer --all) |
| `--project` |  | Filtrar pelo nome exato do diretório do projeto (requer --all). Nome do diretório = subdiretório em ~/.claude/projects/ (cwd com / substituído por -) |
| `--format` |  | Formato de saída (apenas tsv / json; text / brief não suportados) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--all` | Incluir todas as sessões em ~/.claude/projects/ (alternativa a --session-id) |
| `--no-human-message` | Suprimir o campo human_message (célula tsv vazia, json null; estrutura de colunas/campos inalterada). Usa ao partilhar/exportar a saída — as entradas humanas podem conter código, segredos ou texto de negócio. |


### x agent stat pricing

Mostrar a tabela de preços integrada dos modelos (CNY/milhão de tokens) para cálculo de custos entre sessões do agente de IA


- **Exemplos**:

Exemplo: mostrar a tabela de preços como TSV para consulta com awk ou agente de IA

```sh
x agent stat pricing --format tsv
```

Exemplo: mostrar a tabela de preços como JSON

```sh
x agent stat pricing --format json
```

- **Utilização**:

```sh
x agent stat pricing [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--format` |  | Formato de saída |
