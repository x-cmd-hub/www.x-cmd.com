---
url: /mod/ollama/cookbook-1.md
---

# x ollama - Local Large Language Model Runtime Tool

Want to run large language models locally? Ollama makes it easy! `x ollama` wraps Ollama, providing a convenient local AI experience.

## Quick Start

```sh
x ollama                # Start conversation
x ollama chat llama2   # Chat with llama2
```

## Core Features

### Model Management

```sh
x ollama list           # List downloaded models
x ollama pull llama2   # Download model
x ollama rm llama2     # Delete model
```

### Model Running

```sh
x ollama run llama2    # Run model
x ollama chat          # Chat mode
x ollama generate      # Generation mode
```

### Quick Operations

```sh
x ollama <model> "question" # Quick Q&A
```

## Supported Models

*   Llama 2
*   Mistral
*   Code Llama
*   Orca
*   Vicuna

::: tip
First-time use requires downloading models, which takes longer. Once downloaded, subsequent use will be very fast!
:::

## Use Cases

*   Local AI experience
*   Privacy-sensitive scenarios (data stays local)
*   Offline use
*   Development testing
