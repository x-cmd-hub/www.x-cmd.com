---
url: /pt-pt/mod/skill0.md
---
# <span class="flex items-center justify-between gap-1"><span>x skill0</span> <span class="text-x-brand">🔥</span></span>

Skill0 é uma classe especial de skill, concebida como a skill zero.

Agrega metaconhecimento entre domínios, incluindo boas práticas e convenções de dados/comportamento (por ex., rule, score).

Reduzimos a densidade de informação e incentivamos o LLM a usar ferramentas para procurar em tempo real, conforme o ambiente atual, na documentação em primeira mão, na rede e na comunidade de skills (por ex., x rfc, x cve, x wkp, agent-browser), a agir com base na compreensão e a formar, juntamente com a memória, o conjunto de skills personalizado mais adequado.


::: tip As skills gerais fornecem guias operacionais, dados, conhecimento e metodologia atualizados (conteúdo rico, embora nem sempre sejam atualizados continuamente).
Skill0 agrega metaconhecimento entre domínios (boas práticas + convenções de dados/comportamento, por ex., rule, score), carrega menos (por conceção) e incentiva o LLM a usar as ferramentas certas (x wkp / x rfc / x cve, navegadores, motores de pesquisa etc.) para obter o conhecimento mais recente e as práticas mais adequadas ao ambiente atual.
:::

::: tip O LLM atualiza continuamente os seus dados de treino, metodologia e cadeia de raciocínio, mas as alucinações de dados não têm solução — não se pode esperar uma compressão sem perdas. As skills da comunidade e pessoais podem estar desatualizadas ou ter problemas de segurança.
A ideia: aproveitar a capacidade de atualização contínua do LLM para ler skills externas; uma vez compreendidas, verificá-las com dados em primeira mão + lógica formal face ao ambiente atual, e formar, juntamente com a memória, uma coleção de skills personalizada.
:::


## Exemplos

Listar todas as sub-skills.

```sh
x skill0 ls
```

Saída TSV para processamento posterior.

```sh
x skill0 ls --tsv
```

Resolver ccal para o caminho do SKILL.md.

```sh
x skill0 which ccal
```

Na forma bucket/slug.

```sh
x skill0 which data/ccal
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x skill0 ls](/pt-pt/mod/skill0/ls.md) | Listar o catálogo do skill0. Tabela no TTY, TSV no pipe. |
| [x skill0 which](/pt-pt/mod/skill0/which.md) | Resolver um nome de sub-skill para o caminho absoluto. |
