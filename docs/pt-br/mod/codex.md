---
url: /pt-br/mod/codex.md
---
# x codex

O codex é um assistente de programação com IA baseado em terminal, desenvolvido pela OpenAI.

Ele se conecta à API da OpenAI para entender sua base de código local, executar comandos de shell, gerar patches e ajudá-lo em tarefas de desenvolvimento por meio de prompts conversacionais.

Com suporte a execução segura, estratégias de aprovação e compreensão contextual do código, o codex aprimora a experiência do desenvolvedor levando assistência poderosa de IA direto ao seu terminal.

Projeto: https://github.com/openai/codex

## Exemplo

Iniciar o modo de chat interativo

```sh
x codex
```

Gerar código usando um prompt em linguagem natural

```sh
x codex e "用 Rust 实现冒泡排序"
```

Executar um comando descrito em linguagem natural

```sh
x codex e "显示当前目录文件大小，并按大小排序"
```

Entrar no Codex com uma chave de API especificada

```sh
x codex login --api-key "OPENAI_API_KEY"
```

Executar o Codex com um modelo específico

```sh
x codex --model gpt-4.1
```

Executar os comandos gerados em um sandbox somente leitura

```sh
x codex --sandbox read-only
```

Ativar o modo totalmente automático (pedir aprovação somente em caso de falha)

```sh
x codex --full-auto
```

Ativar a pesquisa na web e consultar as bibliotecas assíncronas mais recentes do Rust

```sh
x codex --search "最新的 Rust async 库"
```

Injetar o mecanismo de skills no ambiente Codex em nível de usuário

```sh
x codex skill
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x codex deepseek](/pt-br/mod/codex/deepseek.md) | Iniciar o codex e conectar ao modelo DeepSeek. |
| [x codex kimi](/pt-br/mod/codex/kimi.md) | Iniciar o codex e conectar ao modelo kimi k2. |
| [x codex zhipu](/pt-br/mod/codex/zhipu.md) | Iniciar o codex e conectar ao modelo zhipu. |
| [x codex minimax](/pt-br/mod/codex/minimax.md) | Iniciar o codex e conectar ao modelo MiniMax. |
| [x codex doubao](/pt-br/mod/codex/doubao.md) | Iniciar o codex e conectar ao modelo doubao. |
| [x codex skill](/pt-br/mod/codex/skill.md) | Gerenciar o mecanismo de skills no Codex em nível de usuário |
