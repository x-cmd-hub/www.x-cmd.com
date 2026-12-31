---
url: /pt-br/mod/codex/cookbook-4.md
---

# `x codex skill` - Reúne o saber da comunidade e faz o seu assistente de IA dominar na hora capacidades de parsing e automação.

**Skill** é uma extensão das capacidades de um assistente de IA. Se pensarmos no grande modelo como o "cérebro", a Skill é a sua "caixa de ferramentas". Pelo comando x codex skill, você obtém rapidamente skills prontas (como parsing de documentos, análise de código, chamadas de API etc.) da comunidade x-cmd e as integra sem atrito ao seu fluxo de trabalho.

## Descobrir skills: explore o saber da comunidade

Antes de começar, você pode navegar pela biblioteca de skills pré-definida da comunidade x-cmd. Essas skills foram profundamente otimizadas para vários cenários de produtividade.

```bash
# Consultar a lista de Agent Skills compartilhadas pela comunidade
x codex skill ll
```

![1](/pt-br/image/mod/codex.4_1.webp)

- Identifique os identificadores: a lista mostra identificadores como anthropics/docx (parsing de Word) ou anthropics/frontend-design (design de frontend) etc.

- Veja os detalhes: por este comando você localiza rapidamente uma Skill adequada para a tarefa da hora.

## Instalar skills: plug and play

Quando encontrar uma skill que atenda às necessidades do seu projeto, use o comando add para conseguir um "upgrade em um clique".

```bash
# Adicionar a skill de parsing profundo de docx ao projeto atual
x codex skill add anthropics/docx
```

- Operação automática: este comando cria automaticamente o diretório `.codex/skills` e baixa para dentro dele os arquivos relacionados à skill anthropics/docx.
- Carregamento sem configuração: não é preciso modificar nenhuma configuração global. Ao rodar o x codex, a IA varre esse diretório automaticamente e "desperta" as capacidades pertinentes.

## Gerenciar skills: mantenha o projeto leve

Conforme o projeto evolui, pode ser preciso limpar ou atualizar sua caixa de ferramentas.

### Ver as skills instaladas

Confirme quais "superpoderes" a IA tem no ambiente do projeto atual:

```bash
x codex skill ls
```

### Remover as skills desnecessárias

Mantenha o projeto organizado e evite interferências de ter skills demais quando a IA processa tarefas simples:

```bash
x codex skill rm anthropics/docx
```

## Perguntas frequentes (FAQ)

### Q: Posso personalizar as skills?

Claro! Basta criar uma pasta em `.codex/skills` e escrever um script de execução e um SKILL.md.

### Q: Posso adicionar skills direto de uma URL do GitHub?

O comando `x codex skill add` está em constante evolução e vai passar a permitir adicionar skills direto por URL do GitHub ou por endereço de repositório Git privado.
