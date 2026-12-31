---
url: /pt-br/mod/man/cookbook-1.md
---

# x man - Comando man aprimorado

O comando `x man` é um aprimoramento do comando `man` padrão, oferecendo uma experiência mais conveniente de consulta e uso de páginas man, incluindo busca difusa com `fzf`, explicação de comandos com `mankier` e acesso direto às páginas tldr.

## Início rápido

```sh
x man ls          # Ver o manual do ls
x man git         # Ver o manual do git
```

## Uso básico

O uso básico do comando `x man` é o seguinte:

```bash
x man [OPTION] [keyword]
```

Ou use uma sintaxe mais concisa:

```bash
x man :[keyword]
```

Onde `keyword` é o comando ou a palavra-chave que você quer consultar.

## Principais recursos

### 1. Busca difusa com fzf

O `x man` usa `fzf` por padrão para fornecer uma lista interativa de páginas man, facilitando encontrar rapidamente a documentação desejada. Experimente rodando `x man` sem nenhum parâmetro:

```bash
x man
```

<!-- ![x man fzf](/pt-br/image/mod/xman_fzf.png)  *(Substitua pela captura de tela real)* -->
*(Substitua `/image/mod/xman_fzf.png` pelo caminho real do arquivo de captura de tela)*

### 2. Acesso direto às páginas tldr

Use o prefixo `:` para consultar rapidamente as páginas tldr:

```bash
x man :ssh
```

Isso exibe diretamente a página tldr do comando `ssh`, fornecendo instruções de uso do comando concisas e claras.

### 3. Explicar comandos com mankier

Use a opção `--explain` ou `-e` para obter explicações mais detalhadas dos comandos usando o `mankier`:

```bash
x man -e ssh
```

Isso usa o `mankier` para explicar o comando `ssh`, fornecendo descrições mais fáceis de entender.

### 4. Buscar páginas man por palavra-chave

Use a opção `-k` para buscar páginas man por palavra-chave:

```bash
x man -k disk
```

Isso usa uma interface interativa para listar todas as páginas man que contêm a palavra-chave "disk".

## Uso avançado

### Configuração personalizada (recurso futuro, apenas perspectiva)

Versões futuras podem oferecer configurações personalizadas, como especificar temas do `fzf` ou outras opções de personalização.

## Resumo

O comando `x man` melhora bastante a eficiência de encontrar e usar páginas man ao integrar ferramentas como `fzf` e `mankier`. Seja para consultar rapidamente a documentação de um comando ou para entender em profundidade o uso de comandos, o `x man` oferece soluções convenientes.
Visite [https://x-cmd.com/mod/man](https://x-cmd.com/mod/man) para mais informações.
