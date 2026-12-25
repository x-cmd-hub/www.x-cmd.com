---
url: /pt-pt/start/pkg.md
---

# O módulo pkg e o seu ecossistema

O objetivo inicial era simples: usar rapidamente ferramentas pequenas e comuns em ambientes de sistema mínimos, sem permissões privilegiadas.

À medida que os requisitos cresceram, a funcionalidade expandiu-se:

::::ul
:::li Gestão multiversão
Permite alternar entre várias versões de ferramentas, à semelhança do asdf
:::

:::li Dependências de plugin
Permite dependências ao estilo dos plugins do SQLite
:::

:::li Dependências dinâmicas
Permite dependências dinâmicas como alternativa à compilação estática
:::

:::li Ferramentas de ecossistemas de linguagem
Disponibiliza ferramentas do pip/npm
:::
::::

Atualmente há mais de 500 ferramentas indexadas. A equipa tem de lidar com uma carga de manutenção considerável.

## Princípios centrais

::::ol
:::li Segurança e fiabilidade
- Binários de projetos oficiais têm a maior prioridade
- A autocompilação é a opção secundária
- Mantemos cautela com fontes de terceiros que não são mantidas de forma sistemática
:::

:::li Não duplicar trabalhos já existentes
- Software em nível de sistema é fornecido pelos gestores de pacotes do sistema
- Aplicações com configuração complexa usam imagens de contentor
- Integração do módulo asdf para complementar os pacotes que faltam
- O módulo [install](/pt-pt/mod/install.md) organiza todos os métodos de instalação
:::

:::li Deixar ir
- Abandonar projetos com manutenção descontinuada ou alternativas perfeitas
- Reduzir a carga cognitiva dos utilizadores
- Entradas adicionadas incorretamente são removidas sem afetar o uso
:::
::::

## Declaração de posicionamento

Considera o pkg como um **descarregador de ferramentas comuns e de ambientes de desenvolvimento**, e não como um gestor de pacotes.

| Cenário | Solução recomendada |
|----------|---------------------|
| Ambientes de produção sérios | Gestor de pacotes nativo do sistema |
| Aplicações com configuração complexa | Abordagem de contentor |
| Teste rápido de uma ferramenta | `x <software-name>` |
| Gestão de ambientes de desenvolvimento | `x env` |

Ferramentas adicionais serão acrescentadas conforme a necessidade. Prioridade: Segurança > Estabilidade > Disponibilidade
