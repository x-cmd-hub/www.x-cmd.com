---
url: /pt-br/start/pkg.md
---

# O módulo pkg e seu ecossistema

O objetivo inicial era simples: usar rapidamente ferramentas pequenas e comuns em ambientes de sistema mínimos, sem permissões privilegiadas.

À medida que as requisitos cresceram, a funcionalidade se expandiu:

::::ul
:::li Gerenciamento multiversão
Suporta a troca entre múltiplas versões de ferramentas, comparável ao asdf
:::

:::li Dependências de plugin
Suporta dependências no estilo de plugins do SQLite
:::

:::li Dependências dinâmicas
Suporta dependências dinâmicas como alternativa à compilação estática
:::

:::li Ferramentas de ecossistemas de linguagem
Suporta ferramentas do pip/npm
:::
::::

Atualmente há mais de 500 ferramentas indexadas. O time enfrenta uma pressão de manutenção considerável.

## Princípios centrais

::::ol
:::li Segurança e confiabilidade
- Binários de projetos oficiais têm a maior prioridade
- A autocompilação é a opção secundária
- Mantemos cautela com fontes de terceiros não sistemáticas
:::

:::li Não duplicar trabalhos já existentes
- Software em nível de sistema é fornecido pelos gerenciadores de pacotes do sistema
- Aplicações com configuração complexa usam imagens de contêiner
- Integração do módulo asdf para complementar os pacotes que faltam
- O módulo [install](/pt-br/mod/install.md) organiza todos os métodos de instalação
:::

:::li Deixar ir
- Abandonar projetos com manutenção descontinuada ou perfeitos substitutos
- Reduzir a carga cognitiva dos usuários
- Entradas adicionadas incorretamente são removidas sem afetar o uso
:::
::::

## Declaração de posicionamento

Considere o pkg como um **baixador de ferramentas comuns e ambientes de desenvolvimento**, e não como um gerenciador de pacotes.

| Cenário | Solução recomendada |
|----------|---------------------|
| Ambientes de produção sérios | Gerenciador de pacotes nativo do sistema |
| Aplicações com configuração complexa | Abordagem de contêiner |
| Teste rápido de uma ferramenta | `x <software-name>` |
| Gerenciamento de ambientes de desenvolvimento | `x env` |

Ferramentas adicionais serão acrescentadas conforme a necessidade. Prioridade: Segurança > Estabilidade > Disponibilidade
