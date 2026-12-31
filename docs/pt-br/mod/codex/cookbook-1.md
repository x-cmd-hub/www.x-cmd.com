---
url: /pt-br/mod/codex/cookbook-1.md
---

# `x codex` - Zero barreira para usar o Codex, um comando para conectar DeepSeek/Kimi/Zhipu e transformar o seu terminal em um assistente de programação inteligente!

Este guia ajuda você a entender em minutos os recursos mais comuns do x codex e a começar rápido com o OpenAI Codex, conhecendo as capacidades Powerful de um agente de programação com IA inteligente.

## 1. Zero barreira! Instale e inicie o OpenAI Codex automaticamente

::: tip
Você não precisa instalar o Codex manualmente
:::

**Você não precisa instalar o Codex manualmente**. Ao rodar o comando x codex, o x-cmd detecta automaticamente se o Codex já está instalado no ambiente atual.
Se ainda não estiver, o x-cmd baixa, instala e configura tudo para você, sem nenhuma operação manual durante o processo. Não é preciso instalar o Node.js à mão nem resolver dependências.

## 2. Liberdade de modelos! Conecte ChatGPT, DeepSeek, Kimi, Zhipu e mais modelos de IA

### Conectar os modelos ChatGPT

Por padrão, o Codex usa os modelos da série ChatGPT (como gpt-5-codex, gpt-5 etc.). Para usar esses modelos, você precisa entrar com uma conta ChatGPT ou configurar uma API Key.

Forma de login: na primeira vez que você rodar o x codex, o sistema vai pedir o login. Você pode escolher um dos métodos a seguir:

::::ul
:::li Login com conta ChatGPT
Indicado para assinantes do ChatGPT Plus ou Team. Basta entrar com sua conta ChatGPT, sem configuração adicional
:::

:::li Conexão por API Key
Indicado para desenvolvedores e empresas. Cobrado pelo uso real, pode oferecer maior concorrência e cotas de chamadas
:::
::::

![1](/pt-br/image/mod/codex.1_1.webp)

Depois do login, suas credenciais são criptografadas e salvas localmente de forma automática. Não é preciso entrar de novo nas próximas vezes — o sistema lê sozinho as credenciais salvas.

### Conectar o DeepSeek/Kimi e outros modelos

::: warning Aviso importante
A partir do Codex v0.80.0+, o Codex usa a Responses API como única interface de inferência e não dá mais suporte à API chat/completions. Se o modelo que você quer usar não suportar a Responses API (como o DeepSeek), use uma das soluções abaixo:

1. **Fazer downgrade de versão**: use `x env use codex=v0.80.0` para voltar a uma versão mais antiga
2. **Alternativa**: use o Claude Code com o modelo que você quer

Discussões relacionadas:
- [x-cmd/issues/363](https://github.com/x-cmd/x-cmd/issues/363)
- [openai/codex/discussions/7782](https://github.com/openai/codex/discussions/7782)
:::

Além dos modelos da série ChatGPT, o x codex também aceita conectar outros modelos de IA como motor de backend do Codex.

Por exemplo, você troca o Codex para o modelo DeepSeek com facilidade:
```bash
x deepseek init
x codex ds
```

![2](/pt-br/image/mod/codex.1_2.webp)

Depois de executar os comandos acima, o Codex passa a usar o modelo DeepSeek automaticamente nas conversas e na assistência à programação. Da mesma forma, você pode conectar o Kimi, o Zhipu e outros modelos quando precisar.

::: info
Para métodos mais detalhados de conexão de modelos, consulte a documentação correspondente
:::

Para métodos mais detalhados de conexão de modelos, consulte a documentação correspondente:
- [Conectar o modelo DeepSeek](/pt-br/mod/codex/cookbook-2.md)

## 3. Expanda as AI Skills! Gerencie os Agent Skills do Codex com o x-cmd

O Codex suporta oficialmente o mecanismo de Agent Skills, que permite ao seu Codex lidar melhor com tarefas complexas específicas por meio de Skills estendidas, como escrever documentos técnicos seguindo diretrizes de marca, fazer análises avançadas de dados ou revisar código segundo as melhores práticas. Você gerencia essas Skills pelo comando `skill` do módulo `x codex`. Veja alguns exemplos de uso:

1. Consultar as skills profissionais disponíveis: use o comando `x codex skill ll` para ver a lista de Agent Skills compartilhadas pela **plataforma x-cmd e pela comunidade**.
2. Adicionar skills profissionais ao Claude Code: depois de definir quais skills precisa, use o comando `x codex skill use` para instalar rápido a partir de repositórios remotos ou caminhos locais.

Para saber mais sobre o `x codex skill`, veja o artigo a seguir:
- [x codex skill - gerenciamento de skills profissionais para AI Agents](/pt-br/mod/codex.md)
