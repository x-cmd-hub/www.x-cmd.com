---
url: /pt-br/mod/skill0.md
---
# <span class="flex items-center justify-between gap-1"><span>x skill0</span> <span class="text-x-brand">🔥</span></span>

Skill0 é uma classe especial de skill, projetada como a skill zero.

Ela agrega metaconhecimento entre domínios, incluindo boas práticas e convenções de dados/comportamento (por ex., rule, score).

Reduzimos a densidade de informação e incentivamos o LLM a usar ferramentas para buscar em tempo real, conforme o ambiente atual, na documentação de primeira mão, na rede e na comunidade de skills (por ex., x rfc, x cve, x wkp, agent-browser), a agir com base no entendimento e a formar o conjunto de skills personalizado mais adequado junto com a memória.


::: tip As skills gerais fornecem guias operacionais, dados, conhecimento e metodologia atualizados (conteúdo rico, embora nem sempre sejam atualizados continuamente).
Skill0 agrega metaconhecimento entre domínios (boas práticas + convenções de dados/comportamento, por ex., rule, score), carrega menos (por design) e incentiva o LLM a usar as ferramentas certas (x wkp / x rfc / x cve, navegadores, mecanismos de busca etc.) para obter o conhecimento mais recente e as práticas mais adequadas ao ambiente atual.
:::

::: tip O LLM atualiza continuamente seus dados de treinamento, metodologia e cadeia de raciocínio, mas alucinações de dados não têm solução — não se pode esperar uma compressão sem perdas. As skills da comunidade e pessoais podem estar desatualizadas ou ter problemas de segurança.
A ideia: aproveitar a capacidade de atualização contínua do LLM para ler skills externas; uma vez compreendidas, verificá-las com dados de primeira mão + lógica formal diante do ambiente atual, e formar uma coleção de skills personalizada junto com a memória.
:::


## Exemplo

Listar todos os sub-skills.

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

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x skill0 ls](/pt-br/mod/skill0/ls.md) | Listar o catálogo do skill0. Tabela no TTY, TSV no pipe. |
| [x skill0 which](/pt-br/mod/skill0/which.md) | Resolver um nome de sub-skill para o caminho absoluto. |
