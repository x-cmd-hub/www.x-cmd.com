---
url: /pt-br/mod/ollama/cookbook-1.md
---

# x ollama - Ferramenta de runtime de modelos de linguagem local

Quer rodar modelos de linguagem grandes localmente? O Ollama facilita! O `x ollama` encapsula o Ollama, oferecendo uma experiência de IA local conveniente.

## Início rápido

```sh
x ollama                # Iniciar conversa
x ollama chat llama2   # Conversar com o llama2
```

## Principais recursos

### Gerenciamento de modelos

```sh
x ollama list           # Listar os modelos baixados
x ollama pull llama2   # Baixar o modelo
x ollama rm llama2     # Excluir o modelo
```

### Execução de modelos

```sh
x ollama run llama2    # Executar o modelo
x ollama chat          # Modo chat
x ollama generate      # Modo generate
```

### Operações rápidas

```sh
x ollama <model> "question" # Pergunta rápida
```

## Modelos suportados

*   Llama 2
*   Mistral
*   Code Llama
*   Orca
*   Vicuna

::: tip
O primeiro uso exige baixar os modelos, o que leva mais tempo. Depois de baixados, os usos seguintes serão muito rápidos!
:::

## Casos de uso

*   Experiência de IA local
*   Cenários sensíveis à privacidade (os dados ficam locais)
*   Uso offline
*   Testes de desenvolvimento
